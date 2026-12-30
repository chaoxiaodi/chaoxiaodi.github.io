---
layout: post
title: "AWS outbound identity federation multi-cloud auth practice"
subtitle: '用 AWS 身份免 key 访问阿里云、腾讯云、火山引擎、AWS 中国区、Azure 中国区和 GCP'
author: "chaoxiaodi"
header-style: text
tags:
  - AWS
  - alibabacloud
  - tencentcloud
  - volcengine
  - Azure
  - GCP
  - OIDC
  - auth
  - python
  - Credentials
---

# 前言

之前写过 AWS、OCI、腾讯云、阿里云的 SDK 认证实践

这几篇都遇到了同一个问题

程序要访问其他云 通常得先准备一组长期 AK

比如程序跑在 AWS EC2 上 要同步阿里云、腾讯云的资源

那就得在某个地方放一组阿里云、腾讯云的主 AK

再用这组 AK 去 AssumeRole 进各个账号

使用主 AK 有几个麻烦：

- 长期有效 一旦泄露 所有允许它扮演角色的账号都会受到影响
- 轮换麻烦 换一次要改配置、重启程序
- 每个进程都要持有各家云的主 AK

2025 年底 AWS 出了一个能力 叫 **IAM outbound identity federation**

EC2 上的 instance role 可以调用 AWS STS 获取 **AWS 签名的短期 JWT**

而阿里云、腾讯云、火山引擎、AWS 中国区都支持"拿外部 OIDC token 换临时凭证"

Azure 的 Workload Identity Federation 也接受这个 JWT 换 Entra ID 的 access token

GCP 本身就支持把 AWS 作为身份源

这样 程序跑在 EC2 上 访问这几家云时就**不需要保存长期 key**

本篇把这几家的配置、代码和踩过的坑整理一下

代码都是独立脚本 替换掉尖括号里的占位符就能直接跑


# 整体思路

下面分两种方式介绍 都使用 EC2 的 instance role 作为 AWS 身份

## 路线一：JWT（阿里云、腾讯云、火山引擎、AWS 中国区、Azure）

```text
App (EC2)                      AWS STS                   Target STS                AWS issuer
      |                           |                           |                         |
      |--(1) GetWebIdentityToken->|                           |                         |
      |<-(2) JWT------------------|                           |                         |
      |--(3) AssumeRoleWith* + JWT--------------------------->|                         |
      |                           |                           |--(4) fetch JWKS-------->|
      |                           |                           | (5) verify              |
      |<-(6) mgmt credentials---------------------------------|                         |
      |--(7) AssumeRole target------------------------------->|                         |
      |<-(8) target credentials-------------------------------|                         |
      |                           |                           |                         |
```

1. 程序用 instance role 的凭证调用 AWS STS 的 `GetWebIdentityToken` 拿 JWT
2. JWT 里 `iss` 是 AWS 给你账号生成的 issuer URL `sub` 是你的 IAM 角色 ARN `aud` 是你指定的值
3. 程序拿 JWT 去调目标云的换凭证接口 这一步**不需要目标云的任何凭证**
4. 目标云 STS 去 issuer 的 `jwks.json` 拉公钥
5. 验签 然后按角色信任策略校验 `iss` / `aud` / `sub`
6. 返回管理账号里"联邦角色"的临时凭证
7. 用联邦角色的凭证再 AssumeRole 进真正要访问的目标账号
8. 拿到目标账号的临时凭证 正常调 API

为什么中间要多一个管理账号：

目标账号可能有几十上百个 逐个配置 OIDC 身份提供商 维护起来比较麻烦

所以我在每家云的每个站点单独准备一个**纯管理账号**：

- 里面不放任何业务资源 只放身份提供商、联邦角色和 AssumeRole 权限这些配置
- 目标账号的采集角色只信任这个管理账号 通过 AssumeRole 访问 新增目标账号时不必再配置 OIDC 身份提供商
- 管理账号本身不放业务资源 联邦角色能访问哪些目标账号 由允许扮演的角色范围决定

Azure 也走 JWT 但没有第 7、8 步：

第 3 步换成调 Entra ID 的 token 接口 第 6 步拿到的就是能直接调 Azure API 的 access token

Azure 的权限靠 RBAC 授在管理组或订阅上 不需要再 AssumeRole 进别的账号 所以也不需要管理账号

## 路线二：GCP（AWS 原生身份源）

```text
App (EC2)                      GCP STS                     AWS STS                   GCP API
      |                           |                           |                         |
      | (1) sign                  |                           |                         |
      |--(2) token exchange------>|                           |                         |
      |                           |--(3) GetCallerIdentity--->|                         |
      |                           |<-(4) caller ARN-----------|                         |
      |                           | (5) condition             |                         |
      |<-(6) access token---------|                           |                         |
      |--(7) API call + access token--------------------------------------------------->|
      |                           |                           |                         |
```

1. 程序在本地用 AWS 凭证给一个 `sts:GetCallerIdentity` 请求做 SigV4 签名 **但不发出去**
2. 把这个签名请求交给 GCP STS 做 token 交换
3. GCP 将签名请求发给 AWS 验证调用方身份
4. AWS 回答 `arn:aws:sts::<AWS_ACCOUNT_ID>:assumed-role/<WORKLOAD_ROLE>/<会话名>`
5. GCP 按属性条件判断是否允许这个角色换取 token
6. 返回 GCP access token
7. 带 token 调 GCP API 权限由 IAM 授权决定

GCP 这条路**不需要 JWT** 也**不需要在 AWS 侧做任何配置**

GCP 不需要通过 AssumeRole 访问目标 project 直接在各 project 上给联邦身份授权即可


# 占位符说明

下文所有尖括号都需要替换成你自己的值

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<AWS_ACCOUNT_ID>` | 程序所在的 AWS 账号 | `123456789012` |
| `<WORKLOAD_ROLE>` | EC2 绑定的 instance role 名 | `my-workload-role` |
| `<ISSUER_HOST>` | 开启出站联邦后 AWS 生成的 issuer 主机名 | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.tokens.sts.global.api.aws` |
| `<IDP_NAME>` | 在目标云建的身份提供商名字 | `aws-issuer` |
| `<MGMT_ACCOUNT>` | 目标云里的纯管理账号 只放身份提供商和角色配置 | 阿里云 UID / 腾讯云 UIN / AWS 中国区账号 ID |
| `<MGMT_ROLE>` | 管理账号里信任 OIDC 的联邦角色 | `oidc-federation-role` |
| `<TARGET_ACCOUNT>` / `<TARGET_ROLE>` | 真正要访问的目标账号和角色 | |
| `<SESSION_NAME>` | 会话名 会出现在各家审计日志里 | `my-app` |
| `<GCP_PROJECT_NUMBER>` / `<GCP_PROJECT_ID>` | 放身份池的 GCP project | |
| `<POOL_ID>` / `<PROVIDER_ID>` | GCP 身份池和 provider 的 ID | `aws-issuer` |
| `<ENTRA_TENANT_ID>` | Azure 的 Entra ID 租户 ID | GUID |
| `<APP_CLIENT_ID>` | Entra ID 里应用注册的应用（客户端）ID | GUID |
| `<SUBSCRIPTION_ID>` | 要访问的 Azure 订阅 | GUID |

建议为每家云设置不同的 aud 避免签发给一家云的 token 被用于另一家：

| 目标云 | aud |
|---|---|
| 阿里云 | `sts.aliyuncs.com` |
| 腾讯云 | `sts.cloud.tencent.com` |
| 火山引擎 | `sts.volcengineapi.com` |
| AWS 中国区 | `sts.amazonaws.com.cn` |
| Azure 中国区 | `api://AzureADTokenExchangeChina` |
| Azure 国际区 | `api://AzureADTokenExchange` |

aud 可以自行定义 但签发时传入的值 必须与目标云身份提供商配置的客户端 ID / 受众一致


# AWS 侧配置（签发方）

GCP 不需要这一步

## 1. 开启出站联邦

在 **EC2 instance role 所在的账号** 里开 每个账号只需要开一次

控制台：IAM → Account settings → Outbound Identity Federation → Enable

```bash
aws iam enable-outbound-web-identity-federation
# 查 issuer URL
aws iam get-outbound-web-identity-federation-info
# 看一下公钥 腾讯云配置的时候要用
curl -s https://<ISSUER_HOST>/.well-known/jwks.json
```

开启后会增加 JWT 签发能力 不影响现有的 AssumeRole、instance profile 认证

## 2. 给 instance role 授权

`sts:GetWebIdentityToken` 需要显式授予 IAM 权限 这里同时限制 aud、有效期和签名算法

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:GetWebIdentityToken",
    "Resource": "*",
    "Condition": {
      "ForAllValues:StringEquals": {
        "sts:IdentityTokenAudience": [
          "sts.aliyuncs.com", "sts.cloud.tencent.com",
          "sts.volcengineapi.com", "sts.amazonaws.com.cn",
          "api://AzureADTokenExchangeChina"
        ]
      },
      "Null": { "sts:IdentityTokenAudience": "false" },
      "NumericLessThanEquals": { "sts:DurationSeconds": 300 },
      "StringEquals": { "sts:SigningAlgorithm": "RS256" }
    }
  }]
}
```

## 3. 签发 JWT 并查看内容

```bash
aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience sts.aliyuncs.com --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text \
| python3 -c '
import sys, json, base64
p = sys.stdin.read().strip().split(".")[1]; p += "=" * (-len(p) % 4)
print(json.dumps(json.loads(base64.urlsafe_b64decode(p)), indent=2))'
```

payload 示例：

```json
{
  "aud": "sts.aliyuncs.com",
  "sub": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>",
  "iss": "https://<ISSUER_HOST>",
  "https://sts.amazonaws.com/": {
    "aws_account": "<AWS_ACCOUNT_ID>",
    "source_region": "us-west-2",
    "ec2_source_instance_arn": "arn:aws:ec2:us-west-2:<AWS_ACCOUNT_ID>:instance/i-xxxx",
    "...": "..."
  },
  "exp": 1794441978,
  "iat": 1794441678
}
```

注意两点：

- `sub` 是**纯 role ARN** 不带会话名、不带实例 ID 所以目标云的信任策略可以精确匹配
- JWT 在有效期内就能直接换凭证 **别贴到 jwt.io 这类在线工具里**


# 阿里云

## 云上配置

1. 在管理账号：RAM → 身份提供商 → OIDC
   - 名称：`<IDP_NAME>`
   - 颁发者 URL：`https://<ISSUER_HOST>` 末尾不要带 `/`
   - 验证指纹：填完 URL 控制台会自己算 我这边算出来是 Starfield 的根 CA 有效期到 2037 年 AWS 轮换叶子证书不影响
   - 客户端 ID：`sts.aliyuncs.com`
2. 建一个 RAM 角色 信任主体选这个身份提供商 信任策略：

```json
{
  "Version": "1",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Principal": { "Federated": ["acs:ram::<MGMT_ACCOUNT>:oidc-provider/<IDP_NAME>"] },
    "Condition": {
      "StringEquals": {
        "oidc:iss": "https://<ISSUER_HOST>",
        "oidc:aud": "sts.aliyuncs.com",
        "oidc:sub": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>"
      }
    }
  }]
}
```

3. 给这个联邦角色授 `sts:AssumeRole` 权限 Resource 限定到目标账号的角色 比如 `acs:ram::*:role/<TARGET_ROLE>`

## 命令行测试

`AssumeRoleWithOIDC` 可以匿名调用 curl 直接测：

```bash
TOKEN=$(aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience sts.aliyuncs.com --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text)

curl -s -X POST "https://sts.aliyuncs.com/" \
  --data-urlencode "Action=AssumeRoleWithOIDC" \
  --data-urlencode "Version=2015-04-01" \
  --data-urlencode "Format=JSON" \
  --data-urlencode "Timestamp=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --data-urlencode "OIDCProviderArn=acs:ram::<MGMT_ACCOUNT>:oidc-provider/<IDP_NAME>" \
  --data-urlencode "RoleArn=acs:ram::<MGMT_ACCOUNT>:role/<MGMT_ROLE>" \
  --data-urlencode "RoleSessionName=<SESSION_NAME>" \
  --data-urlencode "OIDCToken=$TOKEN"
```

返回中包含 `Credentials.AccessKeyId` 和 `SecurityToken` 就说明凭证交换成功

国际站同样用 `sts.aliyuncs.com` 但国际站是独立账号体系 身份提供商和角色要在国际站再配一套

## Python

```bash
pip install boto3 alibabacloud_sts20150401 alibabacloud_credentials
```

```python
import boto3
from alibabacloud_credentials.client import Client as CredClient
from alibabacloud_credentials.models import Config as CredConfig
from alibabacloud_sts20150401 import models as sts_models
from alibabacloud_sts20150401.client import Client as StsClient
from alibabacloud_tea_openapi import models as open_api_models

AWS_PROFILE = None  # 本地调试填 profile 名 EC2 上留 None 走 instance role
MGMT_ACCOUNT = "<MGMT_ACCOUNT>"
IDP_NAME = "<IDP_NAME>"
MGMT_ROLE = "<MGMT_ROLE>"
TARGET_ACCOUNT = "<TARGET_ACCOUNT>"
TARGET_ROLE = "<TARGET_ROLE>"
SESSION_NAME = "<SESSION_NAME>"


def get_web_identity_token(audience: str) -> str:
    # GetWebIdentityToken 不支持 global endpoint 会话必须带 region
    session = boto3.Session(profile_name=AWS_PROFILE, region_name="us-west-2")
    resp = session.client("sts").get_web_identity_token(
        Audience=[audience], DurationSeconds=300, SigningAlgorithm="RS256"
    )
    return resp["WebIdentityToken"]


def assume_role_with_oidc(token: str):
    # 匿名调用 Config 里不带任何凭证
    client = StsClient(open_api_models.Config(region_id="cn-beijing"))
    req = sts_models.AssumeRoleWithOIDCRequest(
        oidcprovider_arn=f"acs:ram::{MGMT_ACCOUNT}:oidc-provider/{IDP_NAME}",
        role_arn=f"acs:ram::{MGMT_ACCOUNT}:role/{MGMT_ROLE}",
        oidctoken=token,
        role_session_name=SESSION_NAME,
    )
    return client.assume_role_with_oidc(req).body.credentials


def assume_role(mgmt_cred):
    cred = CredClient(
        CredConfig(
            type="sts",
            access_key_id=mgmt_cred.access_key_id,
            access_key_secret=mgmt_cred.access_key_secret,
            security_token=mgmt_cred.security_token,
        )
    )
    client = StsClient(open_api_models.Config(credential=cred, region_id="cn-beijing"))
    req = sts_models.AssumeRoleRequest(
        role_arn=f"acs:ram::{TARGET_ACCOUNT}:role/{TARGET_ROLE}",
        role_session_name=SESSION_NAME,
    )
    return client.assume_role(req).body.credentials


if __name__ == "__main__":
    mgmt = assume_role_with_oidc(get_web_identity_token("sts.aliyuncs.com"))
    print("mgmt    :", mgmt.access_key_id, mgmt.expiration)
    target = assume_role(mgmt)
    print("target  :", target.access_key_id, target.expiration)
    # target.access_key_id / access_key_secret / security_token
    # 就可以按 type="sts" 交给任何阿里云产品 SDK 了
```

为什么不用 `alibabacloud_credentials` 自带的 `oidc_role_arn` 类型：

它只接受 **token 文件路径**（是给 ACK RRSA 设计的 k8s 会定期往文件里写新 token）

这里的 JWT 通过 API 即时签发 有效期只有 5 分钟 如果只把它写入文件而不更新 SDK 再次刷新凭证时 token 已经过期

默认凭证链也一样 靠的是进程级环境变量 一个进程只能配一组


# 腾讯云

## 云上配置

1. 在管理账号：访问管理 → 身份提供商 → **角色 SSO**（不是用户 SSO 两个页面长得很像）→ OIDC
   - 名称：`<IDP_NAME>`
   - 身份提供商 URL：`https://<ISSUER_HOST>` 末尾不带 `/`
   - 客户端 ID：`sts.cloud.tencent.com`
   - 身份提供商公钥：把 `jwks.json` 的完整内容原样粘进去
   - **身份提供商公钥自动轮转：打开** API 参数 `AutoRotateKey` 默认是 0 如果不开启 AWS 轮换签名密钥后 凭证交换就会失败
2. 建角色 载体选这个身份提供商 条件锁 aud = `sts.cloud.tencent.com`、sub = `arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>`
3. 给联邦角色授 `sts:AssumeRole` 权限 Resource 限定到 `qcs::cam::uin/*:roleName/<TARGET_ROLE>`

## 命令行测试

腾讯云 API 3.0 免签名调用 请求头带 `Authorization: SKIP`：

```bash
TOKEN=$(aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience sts.cloud.tencent.com --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text)

curl -s -X POST "https://sts.tencentcloudapi.com/" \
  -H "Authorization: SKIP" \
  -H "Content-Type: application/json; charset=utf-8" \
  -H "Host: sts.tencentcloudapi.com" \
  -H "X-TC-Action: AssumeRoleWithWebIdentity" \
  -H "X-TC-Version: 2018-08-13" \
  -H "X-TC-Region: ap-guangzhou" \
  -H "X-TC-Timestamp: $(date +%s)" \
  -d "{
    \"ProviderId\": \"<IDP_NAME>\",
    \"WebIdentityToken\": \"$TOKEN\",
    \"RoleArn\": \"qcs::cam::uin/<MGMT_ACCOUNT>:roleName/<MGMT_ROLE>\",
    \"RoleSessionName\": \"<SESSION_NAME>\",
    \"DurationSeconds\": 3600
  }"
```

注意 `ProviderId` 填的是身份提供商的**名称** 不是 ARN

国内站、国际站都可以用 `sts.tencentcloudapi.com` 不用切 `sts.intl` 域名

## Python

```bash
pip install boto3 tencentcloud-sdk-python
```

```python
import boto3
from tencentcloud.common import credential
from tencentcloud.common.common_client import CommonClient
from tencentcloud.common.profile.client_profile import ClientProfile
from tencentcloud.common.profile.http_profile import HttpProfile

AWS_PROFILE = None
MGMT_ACCOUNT = "<MGMT_ACCOUNT>"
IDP_NAME = "<IDP_NAME>"
MGMT_ROLE = "<MGMT_ROLE>"
TARGET_ACCOUNT = "<TARGET_ACCOUNT>"
TARGET_ROLE = "<TARGET_ROLE>"
SESSION_NAME = "<SESSION_NAME>"


def get_web_identity_token(audience: str) -> str:
    session = boto3.Session(profile_name=AWS_PROFILE, region_name="us-west-2")
    resp = session.client("sts").get_web_identity_token(
        Audience=[audience], DurationSeconds=300, SigningAlgorithm="RS256"
    )
    return resp["WebIdentityToken"]


def sts_client(cred=None) -> CommonClient:
    http_profile = HttpProfile()
    http_profile.endpoint = "sts.tencentcloudapi.com"
    client_profile = ClientProfile()
    client_profile.httpProfile = http_profile
    return CommonClient(
        credential=cred,
        region="ap-beijing",
        version="2018-08-13",
        service="sts",
        profile=client_profile,
    )


def assume_role_with_web_identity(token: str) -> dict:
    # credential=None + SkipSign 就是免签名调用
    return sts_client().call_json(
        "AssumeRoleWithWebIdentity",
        {
            "ProviderId": IDP_NAME,
            "WebIdentityToken": token,
            "RoleArn": f"qcs::cam::uin/{MGMT_ACCOUNT}:roleName/{MGMT_ROLE}",
            "RoleSessionName": SESSION_NAME,
        },
        options={"SkipSign": True},
    )["Response"]


def assume_role(mgmt: dict) -> dict:
    cred = credential.Credential(
        mgmt["Credentials"]["TmpSecretId"],
        mgmt["Credentials"]["TmpSecretKey"],
        mgmt["Credentials"]["Token"],
    )
    return sts_client(cred).call_json(
        "AssumeRole",
        {
            "RoleArn": f"qcs::cam::uin/{TARGET_ACCOUNT}:roleName/{TARGET_ROLE}",
            "RoleSessionName": SESSION_NAME,
        },
    )["Response"]


if __name__ == "__main__":
    mgmt = assume_role_with_web_identity(get_web_identity_token("sts.cloud.tencent.com"))
    print("mgmt    :", mgmt["Credentials"]["TmpSecretId"], mgmt["Expiration"])
    target = assume_role(mgmt)
    print("target  :", target["Credentials"]["TmpSecretId"], target["Expiration"])
```

为什么不用 SDK 自带的 `credential.OIDCRoleArnCredential`：

它支持直接传入 token 字符串 不需要像阿里云那样先写入文件

但它不提供过期时间 而且自动刷新时**复用构造时传入的 token** 这个 token 在 5 分钟后过期 后续刷新会失败

另外 SDK 的 `STSAssumeRoleCredential` 只能用**长期 AK** 做源凭证（源码里构造 `Credential` 时没传 token）

因此第二次 AssumeRole 也通过 `CommonClient` 直接调用


# 火山引擎

火山引擎的配置方式和阿里云基本相同：创建 OIDC 身份提供商 再免签名调用 `AssumeRoleWithOIDC`

## 云上配置

1. 在管理账号：访问控制 → 身份提供商 → 新建 OIDC 身份提供商
   - 身份提供商 URL：`https://<ISSUER_HOST>` 末尾不带 `/`
   - 受众（客户端 ID）：`sts.volcengineapi.com`
   - 其余字段按控制台提示填写
2. 建一个联邦角色 信任这个身份提供商 条件锁 aud = `sts.volcengineapi.com`、sub = `arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>`
3. 如果还要进别的目标账号 给联邦角色授 `sts:AssumeRole` 权限 指向目标账号的角色

角色用 TRN 标识 格式是 `trn:iam::<账号ID>:role/<角色名>`（`iam` 后面两个冒号）

## 命令行测试

```bash
TOKEN=$(aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience sts.volcengineapi.com --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text)

curl -s -X POST "https://sts.volcengineapi.com/?Action=AssumeRoleWithOIDC&Version=2018-01-01" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "RoleTrn=trn:iam::<MGMT_ACCOUNT>:role/<MGMT_ROLE>" \
  --data-urlencode "RoleSessionName=<SESSION_NAME>" \
  --data-urlencode "DurationSeconds=3600" \
  --data-urlencode "OIDCToken=$TOKEN"
```

成功时凭证在 `Result.Credentials` 下：`AccessKeyId`、`SecretAccessKey`、`SessionToken`、`Expiration`

`Result.OIDCTokenInfo` 包含火山引擎解析出的 JWT 信息 可以用来核对 `iss` / `aud` / `sub`

失败时看 `ResponseMetadata.Error.Code` 和 `Message`

我没有在官方 API 文档中找到明确的请求格式 最后查了官方 Go SDK `volcengine-go-sdk` 的 `credentials/assume_role_oidc_provider.go` 和 `sts_request.go` 确认使用 POST 表单、`Version=2018-01-01`、不签名

## Python

```bash
pip install boto3 requests
```

```python
import boto3
import requests

AWS_PROFILE = None
MGMT_ACCOUNT = "<MGMT_ACCOUNT>"
MGMT_ROLE = "<MGMT_ROLE>"
SESSION_NAME = "<SESSION_NAME>"


def get_web_identity_token(audience: str) -> str:
    session = boto3.Session(profile_name=AWS_PROFILE, region_name="us-west-2")
    resp = session.client("sts").get_web_identity_token(
        Audience=[audience], DurationSeconds=300, SigningAlgorithm="RS256"
    )
    return resp["WebIdentityToken"]


def assume_role_with_oidc(token: str) -> dict:
    # 免签名：普通的表单 POST 就行 不需要任何火山引擎凭证
    resp = requests.post(
        "https://sts.volcengineapi.com/",
        params={"Action": "AssumeRoleWithOIDC", "Version": "2018-01-01"},
        data={
            "RoleTrn": f"trn:iam::{MGMT_ACCOUNT}:role/{MGMT_ROLE}",
            "RoleSessionName": SESSION_NAME,
            "DurationSeconds": 3600,
            "OIDCToken": token,
        },
        timeout=30,
    )
    body = resp.json()
    error = body.get("ResponseMetadata", {}).get("Error")
    if error:
        raise RuntimeError(f"AssumeRoleWithOIDC failed: {error}")
    return body["Result"]["Credentials"]


if __name__ == "__main__":
    cred = assume_role_with_oidc(get_web_identity_token("sts.volcengineapi.com"))
    print(cred["AccessKeyId"], cred["Expiration"])
```

拿到的 `AccessKeyId` / `SecretAccessKey` / `SessionToken` 就是一组标准的 STS 临时凭证 可以直接交给火山引擎官方 SDK

如果还要第二跳 AssumeRole 进目标账号：这个接口和普通 OpenAPI 一样要做火山引擎的 V4 签名 建议直接用官方 SDK 拿这组临时凭证去调 `AssumeRole` 本文没有展开


# AWS 中国区

AWS 中国区是独立的 partition 国际站的角色不能直接 AssumeRole 过去

2026 年 11 月 AWS 支持了**跨 partition 联邦**：国际站签的 JWT 可以拿到中国区 `AssumeRoleWithWebIdentity`

（同一个 partition 内不支持这种方式 跨账号访问仍使用 AssumeRole）

AWS 官方特别提示：跨 partition 访问要先找合规团队确认 中国区尤其注意

## 云上配置

1. 在中国区管理账号：IAM → 身份提供者 → OpenID Connect
   - URL：`https://<ISSUER_HOST>`
   - 受众：`sts.amazonaws.com.cn`
   - 身份提供者名称固定为 issuer 主机名 不支持自定义
2. 联邦角色信任策略 条件键是"issuer 主机名:claim"的形式 还可以锁 `source_region`：

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws-cn:iam::<MGMT_ACCOUNT>:oidc-provider/<ISSUER_HOST>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "<ISSUER_HOST>:sub": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>",
        "<ISSUER_HOST>:aud": "sts.amazonaws.com.cn",
        "<ISSUER_HOST>:source_region": "us-west-2"
      }
    }
  }]
}
```

3. 给联邦角色授 `sts:AssumeRole` 权限 指向中国区各目标账号的角色

## 命令行测试

```bash
TOKEN=$(aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience sts.amazonaws.com.cn --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text)

aws sts assume-role-with-web-identity \
  --region cn-north-1 --endpoint-url https://sts.cn-north-1.amazonaws.com.cn \
  --role-arn arn:aws-cn:iam::<MGMT_ACCOUNT>:role/<MGMT_ROLE> \
  --role-session-name <SESSION_NAME> \
  --web-identity-token "$TOKEN" \
  --no-sign-request \
  --query Credentials --output json
```

## Python

```python
import boto3
from botocore import UNSIGNED
from botocore.config import Config

AWS_PROFILE = None
MGMT_ACCOUNT = "<MGMT_ACCOUNT>"
MGMT_ROLE = "<MGMT_ROLE>"
TARGET_ACCOUNT = "<TARGET_ACCOUNT>"
TARGET_ROLE = "<TARGET_ROLE>"
SESSION_NAME = "<SESSION_NAME>"


def get_web_identity_token(audience: str) -> str:
    session = boto3.Session(profile_name=AWS_PROFILE, region_name="us-west-2")
    resp = session.client("sts").get_web_identity_token(
        Audience=[audience], DurationSeconds=300, SigningAlgorithm="RS256"
    )
    return resp["WebIdentityToken"]


def assume_role_with_web_identity(token: str) -> dict:
    # 不签名 也就不需要任何中国区凭证；region 决定落到哪个 partition
    sts = boto3.client(
        "sts", region_name="cn-north-1", config=Config(signature_version=UNSIGNED)
    )
    return sts.assume_role_with_web_identity(
        RoleArn=f"arn:aws-cn:iam::{MGMT_ACCOUNT}:role/{MGMT_ROLE}",
        RoleSessionName=SESSION_NAME,
        WebIdentityToken=token,
    )["Credentials"]


def assume_role(mgmt: dict) -> dict:
    session = boto3.Session(
        aws_access_key_id=mgmt["AccessKeyId"],
        aws_secret_access_key=mgmt["SecretAccessKey"],
        aws_session_token=mgmt["SessionToken"],
        region_name="cn-north-1",
    )
    return session.client("sts").assume_role(
        RoleArn=f"arn:aws-cn:iam::{TARGET_ACCOUNT}:role/{TARGET_ROLE}",
        RoleSessionName=SESSION_NAME,
    )["Credentials"]


if __name__ == "__main__":
    # 跨 partition 一个 token 只能带一个 aud 带多个会被拒
    mgmt = assume_role_with_web_identity(get_web_identity_token("sts.amazonaws.com.cn"))
    target = assume_role(mgmt)
    print(target["AccessKeyId"], target["Expiration"])
```


# Azure

Azure 的 Workload Identity Federation 官方文档里直接列了 AWS IAM outbound identity federation 这个场景

我实测的是 **Azure 中国区（世纪互联）** 国际区流程相同 换成国际区的 endpoint 和 aud 即可（国际区我没有实测）

Azure 中国区和国际区是两套独立的 Entra ID 目录 token 不能跨云用 两边要各配一份

## 云上配置

1. 在 Entra 管理中心（中国区 `entra.microsoftonline.cn` 国际区 `entra.microsoft.com`）：应用注册 → 选一个应用 → 证书和密码 → 联合凭据 → 添加凭据
   - 联合凭据方案：**其他颁发者**
   - 颁发者：`https://<ISSUER_HOST>` 末尾不带 `/`
   - 类型：**显式使用者标识符**
   - 值：`arn:aws:iam::<AWS_ACCOUNT_ID>:role/<WORKLOAD_ROLE>`
   - 名称：`<IDP_NAME>`
   - 受众：保持默认 中国区门户默认就是 `api://AzureADTokenExchangeChina` 国际区是 `api://AzureADTokenExchange`
2. 在管理组或订阅的 访问控制(IAM) 里把角色分配给这个应用 只读采集可以用内置的 Reader 也可以用自定义角色 比如：

```json
"actions": [
  "Microsoft.Resources/subscriptions/read",
  "Microsoft.Compute/virtualMachines/read",
  "Microsoft.Compute/disks/read",
  "Microsoft.Network/networkInterfaces/read",
  "Microsoft.Network/publicIPAddresses/read",
  "Microsoft.Network/natGateways/read"
]
```

颁发者、使用者标识符、受众三个值都是**区分大小写的完全匹配** 填错了创建时不会报错 换 token 时才失败

## 命令行测试

Entra ID 的 token 接口用的是 OAuth2 client credentials 把 JWT 当作 `client_assertion` 传进去 不需要 client secret：

```bash
TOKEN=$(aws sts get-web-identity-token \
  --region us-west-2 --endpoint-url https://sts.us-west-2.amazonaws.com \
  --audience api://AzureADTokenExchangeChina --signing-algorithm RS256 --duration-seconds 300 \
  --query WebIdentityToken --output text)

curl -s -X POST "https://login.chinacloudapi.cn/<ENTRA_TENANT_ID>/oauth2/v2.0/token" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=<APP_CLIENT_ID>" \
  --data-urlencode "scope=https://management.chinacloudapi.cn/.default" \
  --data-urlencode "client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer" \
  --data-urlencode "client_assertion=$TOKEN"
```

返回里有 `access_token` 就说明换取成功 这个 token 可以直接带在 `Authorization: Bearer` 里调 ARM

国际区对应换成 `login.microsoftonline.com` 和 `https://management.azure.com/.default` aud 换成 `api://AzureADTokenExchange`

## Python

```bash
pip install boto3 azure-identity azure-mgmt-compute
```

```python
import boto3
from azure.core import AzureClouds
from azure.identity import AzureAuthorityHosts, ClientAssertionCredential
from azure.mgmt.compute import ComputeManagementClient

AWS_PROFILE = None
TENANT_ID = "<ENTRA_TENANT_ID>"
CLIENT_ID = "<APP_CLIENT_ID>"
SUBSCRIPTION_ID = "<SUBSCRIPTION_ID>"

# 中国区；国际区三个值分别换成
# AzureAuthorityHosts.AZURE_PUBLIC_CLOUD / AzureClouds.AZURE_PUBLIC_CLOUD / "api://AzureADTokenExchange"
AUTHORITY = AzureAuthorityHosts.AZURE_CHINA
CLOUD = AzureClouds.AZURE_CHINA_CLOUD
AUDIENCE = "api://AzureADTokenExchangeChina"


def get_web_identity_token() -> str:
    session = boto3.Session(profile_name=AWS_PROFILE, region_name="us-west-2")
    resp = session.client("sts").get_web_identity_token(
        Audience=[AUDIENCE], DurationSeconds=300, SigningAlgorithm="RS256"
    )
    return resp["WebIdentityToken"]


def azure_credential() -> ClientAssertionCredential:
    # 传的是函数不是 token 字符串：SDK 每次换新 token 都会重新调用 拿到新签发的 JWT
    return ClientAssertionCredential(
        TENANT_ID, CLIENT_ID, get_web_identity_token, authority=AUTHORITY
    )


if __name__ == "__main__":
    # cloud_setting 决定 ARM endpoint 和 token scope；authority 决定去哪个 Entra ID 换 token
    client = ComputeManagementClient(
        azure_credential(), SUBSCRIPTION_ID, cloud_setting=CLOUD
    )
    for vm in client.virtual_machines.list_all():
        print(vm.location, vm.name)
```

Azure 这里可以直接用 SDK 的凭证类：

`ClientAssertionCredential` 接受的是一个**返回 JWT 的函数** SDK 每次换新 token 时都会调用它 所以不会像阿里云、腾讯云那样复用已经过期的 JWT

中国区要**同时指定两处**：

- `authority` 决定去哪个 Entra ID 登录 azure-identity 不认 `AzureClouds` 要单独传
- `cloud_setting` 决定 ARM endpoint 和 token scope

只改其中一处的话 会拿国际区的 token 去调中国区的 ARM（或者反过来） 认证直接失败


# GCP

GCP 的 Workload Identity Federation 内置了 AWS 身份源

不需要 JWT AWS 侧也不需要任何配置

## 云上配置

1. IAM & Admin → Workload Identity Federation → 创建身份池 `<POOL_ID>`
2. 添加 provider 类型选 **AWS** ID `<PROVIDER_ID>` 填 AWS account ID `<AWS_ACCOUNT_ID>`
3. 属性映射保留控制台给的 AWS 默认映射 里面有一个 `attribute.aws_role`（去掉会话名的角色 ARN）
4. **属性条件一定要填** 不填的话这个 AWS 账号里任何角色都能换 token：

```text
attribute.aws_role == "arn:aws:sts::<AWS_ACCOUNT_ID>:assumed-role/<WORKLOAD_ROLE>"
```

5. 到要访问的 project：IAM → Grant access principal 填 principalSet 角色选你要的（比如自定义的只读角色）：

```text
principalSet://iam.googleapis.com/projects/<GCP_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/attribute.aws_role/arn:aws:sts::<AWS_ACCOUNT_ID>:assumed-role/<WORKLOAD_ROLE>
```

这里有几个容易错的地方：

- 用 `principalSet://.../attribute.aws_role/...` 不要用控制台池详情页给的 `principal://.../subject/...` 模板 后者匹配的是**带会话名的完整 ARN** EC2 的会话名就是实例 ID 换台机器就失效
- ARN 是 `arn:aws:sts::...:assumed-role/...` 不是 IAM 角色的 `arn:aws:iam::...:role/...`
- 身份池只要建在一个 project 里 授权可以在任何 project 上做 principalSet 里写的始终是**放身份池那个 project 的 number**
- 自定义角色是 project 级的 多个 project 要么每个都建一份 要么用 organization 级自定义角色

## 命令行测试

`create-cred-config` 生成的 json **不含任何密钥** 只记录 AWS 凭证的获取方式和 token 交换地址：

```bash
gcloud iam workload-identity-pools create-cred-config \
  projects/<GCP_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/providers/<PROVIDER_ID> \
  --aws --enable-imdsv2 \
  --output-file=gcp-from-aws.json

gcloud auth login --cred-file=gcp-from-aws.json
gcloud compute instances list --project <GCP_PROJECT_ID>
```

不加 `--service-account` 就是直接授权联邦身份 加了就变成扮演服务账号

这个配置文件默认从 EC2 元数据取 AWS 凭证 所以要在 EC2 上跑

如果代码里直接用 `GOOGLE_APPLICATION_CREDENTIALS=gcp-from-aws.json` 也能工作 同样只限 EC2

## Python

想在本地用 profile 调试 就自己给 `google-auth` 提供 AWS 凭证：

```bash
pip install boto3 google-auth requests google-cloud-compute
```

```python
import boto3
from google.auth import aws
from google.cloud import compute_v1

AWS_PROFILE = None
AWS_REGION = "us-west-2"
GCP_PROJECT_NUMBER = "<GCP_PROJECT_NUMBER>"
GCP_PROJECT_ID = "<GCP_PROJECT_ID>"
POOL_ID = "<POOL_ID>"
PROVIDER_ID = "<PROVIDER_ID>"

AUDIENCE = (
    f"//iam.googleapis.com/projects/{GCP_PROJECT_NUMBER}/locations/global"
    f"/workloadIdentityPools/{POOL_ID}/providers/{PROVIDER_ID}"
)


class Boto3CredentialsSupplier(aws.AwsSecurityCredentialsSupplier):
    # google-auth 默认去 EC2 元数据取凭证；这里改成从 boto3 会话取
    # boto3 的凭证自己会刷新 所以每次都现取
    def __init__(self, session: boto3.Session, region: str):
        self._session = session
        self._region = region

    def get_aws_security_credentials(self, context, request):
        frozen = self._session.get_credentials().get_frozen_credentials()
        return aws.AwsSecurityCredentials(frozen.access_key, frozen.secret_key, frozen.token)

    def get_aws_region(self, context, request):
        return self._region


def gcp_credentials():
    return aws.Credentials(
        audience=AUDIENCE,
        subject_token_type="urn:ietf:params:aws:token-type:awstest_request",
        # 不传 scope 会报 invalid_request: Scope(s) must be provided
        scopes=["https://www.googleapis.com/auth/cloud-platform"],
        aws_security_credentials_supplier=Boto3CredentialsSupplier(
            boto3.Session(profile_name=AWS_PROFILE), AWS_REGION
        ),
    )


if __name__ == "__main__":
    client = compute_v1.InstancesClient(credentials=gcp_credentials())
    for zone, scoped in client.aggregated_list(project=GCP_PROJECT_ID):
        for instance in scoped.instances or []:
            print(zone, instance.name)
```

`aws.Credentials` 是 google-auth 凭证对象 会在 token 过期后重新获取

可以直接传给 Google Cloud 客户端库 由它处理刷新


# 确认是否使用联邦认证

请求成功后 还可以查看审计日志 确认实际使用了联邦身份 避免程序仍在使用旧配置中的长期 key：

| 云 | 看哪里 | 看什么 |
|---|---|---|
| 阿里云 | 目标账号的操作审计 切到对应地域 | `userIdentity.type` 是 `assumed-role` `userName` 是 `<TARGET_ROLE>:<SESSION_NAME>` |
| 腾讯云 | 目标账号的操作审计 | `sessionContext.extraInfo` 里的 `assumerOwnerUin` 等于管理账号 |
| AWS 中国区 | 管理账号的 CloudTrail | `AssumeRoleWithWebIdentity` 事件 `userIdentity.type` 是 `WebIdentityUser` `identityProvider` 是 issuer 主机名 |
| GCP | 身份池详情页 | "Workload Identity Federation usage" 图表出现成功的 token 交换 |

阿里云操作审计按地域展示 读事件（`DescribeInstances` 这种）要把"读写类型"选成全部

CloudTrail 事件历史有 5 到 15 分钟延迟 执行后可能需要等一会儿才能查到


# 踩坑记录

1. **管理员角色也有 JWT 签发权限**：开启出站联邦后 账号里拥有 `sts:GetWebIdentityToken` 权限的身份都能签发 包括附加了 `AdministratorAccess` 的角色。因此目标云的信任条件**必须限制 `sub`** 只校验 `iss` 和 `aud` 不够
2. **只能走区域 endpoint**：`GetWebIdentityToken` 不支持 global endpoint 会话一定要带 region。EC2 instance role 默认没有 region 不写就会失败
3. **修改签发地域时要检查信任条件**：JWT 里有 `source_region` AWS 中国区信任策略锁了它的话 以后改签发地域要同步改信任策略
4. **跨 partition 只能一个 aud**：AWS 中国区 `AssumeRoleWithWebIdentity` 会拒绝带多个 aud 的 token
5. **权限策略要包含新 aud**：每加一家目标云 instance role 的 `sts:IdentityTokenAudience` 允许列表都要加上 不然签发时报 `AccessDenied ... no identity-based policy allows the sts:GetWebIdentityToken action`
6. **腾讯云角色 SSO ≠ 用户 SSO**：两个页面字段很像 我们要的是"角色 SSO"
7. **腾讯云公钥自动轮转默认关**：API 默认 `AutoRotateKey=0` 记得打开
8. **阿里云指纹**：控制台算的是 issuer HTTPS 证书链上 CA 的指纹 最多可以填 5 个 证书轮转时先加新的再删旧的
9. **GCP 必须传 scope**：自己 refresh `aws.Credentials` 时不传 `scopes` 直接报 `Scope(s) must be provided`
10. **GCP 用 principalSet**：用 `principal://.../subject/...` 的话 换台 EC2 就失效
11. **复用已有角色时保留原有信任策略**：建议联邦角色在管理账号里新建；如果复用一个已经在用的角色（比如原来被主 AK 用户扮演）加 OIDC 信任时要追加 Statement 别把原来的覆盖了
12. **issuer URL 稳定性**：AWS 文档没有说明关闭后重新开启出站联邦 是否会改变 issuer URL 因此建议保持开启 避免影响已有配置
13. **签发方只能是 AWS**：阿里云、腾讯云都没有面向工作负载的出站联邦（阿里云的 OAuth 应用是给"人"登录授权用的 不是给 ECS 实例角色用的）。如果程序跑在阿里云、腾讯云的云主机上要访问 AWS 就没有对等方案了
14. **Azure 缺权限时列表接口不报错**：订阅级的 `list_all` 在角色缺少某类资源的 `*/read` 时 返回的是 HTTP 200 和空的 `value` 不是 403。我遇到的情况是 VM、磁盘都能列出来 NAT 网关一直是空 最后发现自定义角色里没加 `Microsoft.Network/natGateways/read`。和 AWS、阿里云缺权限直接报错不一样 某类资源一直为空时先查角色的 actions
15. **Azure 中国区的 aud 和国际区不同**：中国区是 `api://AzureADTokenExchangeChina` 国际区是 `api://AzureADTokenExchange` instance role 的 `sts:IdentityTokenAudience` 允许列表里要加对应的值
16. **Azure 联合凭据生效有延迟**：刚添加完马上换 token 可能报 `AADSTS70021: No matching federated identity record found` 等几分钟再试
17. **Azure 自定义角色在管理组上时 要到管理组里改**：角色的可分配范围是管理组的话 在订阅的访问控制页面里它的 编辑 / 删除 / 克隆 都是灰的 要打开对应管理组的 访问控制 页面 并且在管理组上有 Owner 或 User Access Administrator 权限


# 几个选择的原因

- **为什么不用 Vault 这类凭证中心**：Vault 的动态凭证引擎不覆盖腾讯云、华为云、UCloud 这些 而且要多运维一个有状态组件。联邦只用各家云原生能力
- **为什么用纯管理账号而不是每个账号配一套**：身份提供商只需在管理账号配置 目标账号只需配置信任管理账号的角色；管理账号不放业务资源 便于集中管理联邦权限和查看审计记录
- **为什么 RS256**：AWS 支持 ES384 和 RS256 国内几家云的文档都没有列出支持的算法 因此这里选择兼容性较好的 RS256
- **为什么 JWT 只给 300 秒**：JWT 签发后就用于换取临时凭证 不需要长期保留 设为 300 秒可以缩短泄露后的可用时间
- **为什么 GCP 直接授权联邦身份 不扮演服务账号**：直接授权可以省去服务账号的配置和一次 `generateAccessToken` 调用。Compute Engine、GKE 的读取接口都支持联邦身份直接访问；遇到不支持的 GCP 产品再改成扮演服务账号
- **为什么自己调 STS 接口 不用 SDK 的 OIDC 凭证类**：阿里云的 OIDC 凭证类只接受 token 文件 腾讯云的自动刷新会复用已过期的 token。自己调接口拿到凭证 刷新时机由自己控制（比如按过期时间缓存）
- **为什么 Azure 反而用 SDK 的凭证类**：`ClientAssertionCredential` 接受的是返回 JWT 的函数 每次换新 token 都会重新签发 上面那两个问题它都没有
- **为什么 Azure 不用管理账号**：Azure 的授权是 RBAC 挂在管理组上就能覆盖下面所有订阅 换到的 token 就是最终凭证 没有 AssumeRole 这一跳 也就不需要中转账号

其他几家我也查了一下：UCloud、Cloudflare、Akamai、Gcore、白山云目前都没找到原生支持 只能继续用长期凭证 尽量缩小权限、设过期时间、定期轮换


# 版本

本文代码对应的 SDK 版本 供参考：

| 包 | 版本 |
|---|---|
| boto3 / botocore | 1.43.88 |
| alibabacloud_credentials | 1.0.8 |
| tencentcloud-sdk-python | 3.1.204 |
| google-auth | 2.56.0 |
| azure-identity | 1.27.1 |
| azure-mgmt-compute | 39.0.0 |

`GetWebIdentityToken` 是 2025 年底的新接口 较旧版本的 boto3 没有 `get_web_identity_token` 方法


# 参考

- [AWS: Federating AWS identities to external services](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound.html)
- [AWS: Getting started with outbound identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_getting_started.html)
- [AWS: Controlling access with IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_policies.html)
- [AWS Blog: Simplify access to external services using AWS IAM Outbound Identity Federation](https://aws.amazon.com/blogs/aws/simplify-access-to-external-services-using-aws-iam-outbound-identity-federation/)
- [AWS: Federating AWS identities across AWS partitions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_cross_partition.html)
- [AWS: Setting up cross-partition identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_cross_partition_setup.html)
- [AWS: Controls for cross-partition identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_cross_partition_controls.html)
- [AWS Security Blog: Simplify cross-partition access with AWS IAM outbound identity federation](https://aws.amazon.com/blogs/security/simplify-cross-partition-access-with-aws-iam-outbound-identity-federation/)
- [阿里云：AssumeRoleWithOIDC](https://help.aliyun.com/zh/ram/developer-reference/api-sts-2015-04-01-assumerolewithoidc)
- [阿里云：管理 OIDC 身份提供商](https://help.aliyun.com/zh/ram/user-guide/manage-an-oidc-idp)
- [阿里云：管理访问凭证（Python SDK）](https://help.aliyun.com/zh/sdk/developer-reference/v2-manage-python-access-credentials)
- [腾讯云：申请 OIDC 角色临时访问凭证（AssumeRoleWithWebIdentity）](https://cloud.tencent.com/document/product/1312/73070)
- [腾讯云：创建角色 OIDC 配置（CreateOIDCConfig）](https://cloud.tencent.com/document/product/598/73473)
- [腾讯云：Python SDK 凭证说明](https://cloud.tencent.com/document/sdk/python)
- [Microsoft Entra: Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Microsoft Entra: Create a trust relationship with an external identity provider](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust)
- [Microsoft Entra: Workload identity federation considerations](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-considerations)
- [Azure 中国区：Workload identity federation](https://docs.azure.cn/en-us/entra/workload-id/workload-identity-federation)
- [GCP: Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation)
- [GCP: Configure Workload Identity Federation with AWS or Azure VMs](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-other-clouds)
- [火山引擎：角色扮演（含 AssumeRoleWithOIDC）](https://www.volcengine.com/docs/6257/86373?lang=zh)
- [火山引擎：获取临时密钥（STS，含 RoleTrn 格式）](https://www.volcengine.com/docs/6973/337759)
- [volcengine-go-sdk：assume_role_oidc_provider.go](https://github.com/volcengine/volcengine-go-sdk/blob/master/volcengine/credentials/assume_role_oidc_provider.go)
- [volcengine-go-sdk：sts_request.go](https://github.com/volcengine/volcengine-go-sdk/blob/master/volcengine/credentials/sts_request.go)
