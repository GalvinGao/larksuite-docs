---
document_id: '7712077965676776897'
directory_id: '7262980135904346117'
title: 使用本地公钥完成应用认证
full_path: /uAjLw4CM/ukTMukTMukTM/authentication-management/access-token/authenticate-an-app-with-a-local-public-key-using-lark-cli
breadcrumb:
- Server API
- Authenticate and Authorize
- Get Access Tokens
- Authenticate an App with a Local Public Key
document_type: GuideDocumentType
updated_at: 2026-11-27T04:11:51Z
source_url: https://open.larksuite.com/document/uAjLw4CM/ukTMukTMukTM/authentication-management/access-token/authenticate-an-app-with-a-local-public-key-using-lark-cli
---

# 使用本地公钥完成应用认证
> 本文仅介绍由应用本地私钥签名、Lark 保存公钥的认证方式。如需由外部 Issuer 签发 Client Assertion，请参考[管理员设置应用认证方式](https://www.larksuite.com/hc/zh-CN/articles/138592711678?from=in-app-management)。

本地公钥认证使用非对称密钥验证应用身份。该认证流程向 Lark 提交公钥和使用私钥签名的 Client Assertion，无需提交私钥。Lark CLI 自动生成的私钥由 CLI 在本地管理；自行接入的应用由开发者负责保管私钥。

# 功能简介

应用使用本地私钥对 Client Assertion 进行签名，Lark 根据已登记的公钥验证签名。该方式适用于希望在获取访问凭证时，使用本地私钥签名的 Client Assertion 代替 App Secret 完成应用身份认证的场景。

# 使用前须知

- 每个应用默认最多添加 **5 个**本地公钥，实际数量上限以上传页面提示为准。

- 同一公钥不能重复添加。系统按照 RFC 7638，对公钥 JWK 的必需字段进行规范化后计算 SHA\-256 摘要，并将摘要的无填充 Base64URL 编码作为公钥指纹，用于验签时定位公钥。

- 私钥不得上传至 Lark，也不要写入代码仓库、日志或共享文档。

# 配置方式

你可以选择以下任一方式。推荐使用 Lark CLI 自动配置，以降低私钥误传和配置错误的风险。

## 方式一：通过 Lark CLI 自动配置

**适用场景：** 使用 Lark CLI 创建新应用，或为已有应用启用本地公钥认证。

**版本要求**：Lark CLI 最低支持版本 v1\.0\.101。

使用以下命令前，请确认已安装支持 `--private-key-jwt` 参数的 Lark CLI。可运行 `lark-cli --version` 查看当前版本。

### 创建新应用

在终端运行以下命令，创建新应用并登记由 Lark CLI 生成的公钥：

```bash
lark-cli config init --new --private-key-jwt --brand lark
```

### 为已有应用添加密钥对

在终端运行以下命令，为已有应用生成新的密钥对，并在浏览器中确认后完成公钥登记：

```Thrift
lark-cli config init --app-id <APP_ID> --private-key-jwt
```

### 完成配置

1. 打开终端展示的链接或扫描二维码，在浏览器中创建或选择已有应用，并完成授权。

![UnEqbGXmToiExzxenq2cxaQCnlg.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/3567014793f2b517cfa0e3e5f987732c_0rfVOFJohG.png?height=1916&lazyload=true&maxWidth=500&width=3456)
![IwTabsn2JooKu2xFknZcf2pinXf.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/0e155f0910d294fd9dbc56a48609a080_KXRQit1XDW.png?height=1916&lazyload=true&maxWidth=500&width=3456)

2. 返回终端，等待 Lark CLI 完成配置。

Lark CLI 会在本地生成 ES256（ECDSA P\-256）密钥对，并优先使用操作系统的安全密钥存储。私钥仅保留在本地，不会上传或显示在命令输出中。

## 方式二：手动上传公钥

**适用场景：** 已经自行生成并保管密钥，或需要让现有应用使用指定密钥。

> 以下示例需先安装 OpenSSL。示例中的 `private.pem` 为未使用密码加密的 PKCS\#8 格式 PEM 私钥，用于本地签名；`public.pem` 为 PEM 公钥，用于后续上传。已有私钥时，仅执行公钥导出命令，并将 `private.pem` 替换为实际私钥文件路径。
> 
> 

**谁能操作**

|角色|可执行的操作|
|---|---|
|应用所有者 / 应用管理员|新增、查看和删除公钥。|
|应用协作者（开发角色）|可查看认证方式和公钥摘要，但不能修改凭证。|
|应用协作者（运营角色）|不展示公钥列表，无法执行公钥操作。|

**操作步骤**

1. 在可信环境中准备密钥对，并妥善保存私钥。已有私钥时可直接导出公钥；如需新建密钥对，以下以 `ES256`（ECDSA P\-256）为例。运行以下命令生成私钥：

    ```bash
    openssl genpkey \
      -algorithm EC \
      -pkeyopt ec_paramgen_curve:P-256 \
      -out private.pem
    ```

    导出公钥：

    ```bash
    openssl pkey \
      -in private.pem \
      -pubout \
      -out public.pem
    ```

2. 登录 Lark 开放平台，在[开发者后台](https://open.larksuite.com/app)选择目标应用，在**凭证与基础信息**页面的公钥管理区域单击**添加公钥**。

3. 填写公钥名称，选择粘贴 PEM 格式的公钥内容或直接上传公钥文件，然后保存。系统校验通过后会生成对应的公钥指纹。

4. 如需让 Lark CLI 使用这把私钥，运行：

    ```bash
    lark-cli config init \
      --app-id <APP_ID> \
      --private-key-file <PRIVATE_KEY_PEM_PATH>
    ```

Lark CLI 不会复制指定的私钥文件。后续调用依赖该文件及其路径，请确保文件持续可用，并仅授予运行账号读取权限。

# 公钥格式与强度要求

|签名算法|密钥要求|
|---|---|
|`ES256`|ECDSA P\-256|
|`RS256`|RSA 2048–4096 位|

Lark CLI 自动配置时生成 `ES256`（ECDSA P\-256）密钥对。

- **公钥内容与文件：** 手动上传仅支持 PEM 格式的公钥，例如 PUBLIC KEY 或 RSA PUBLIC KEY；不支持证书、私钥或同时包含多个 PEM Block。

- **名称与大小：** 公钥名称不能为空，最长 128 个字符；公钥内容最多 16 KiB。

# 使用与轮换建议

- 使用本地公钥认证时，JWT Header 必须且仅可包含 `typ`、`alg` 和 `kid`：`typ` 必须为 `JWT`；`alg` 必须为 `ES256` 或 `RS256`，并与密钥类型一致；`kid` 必须为已登记公钥对应的公钥指纹，可在开发者后台的公钥管理区域查看并复制。

    ```json
    {
      "typ": "JWT",
      "alg": "ES256",
      "kid": "<REGISTERED_KID>"
    }
    ```

- Client Assertion 的 `iss` 和 `sub` 必须为应用的 Client ID。`aud` 为 `accounts.larksuite.com`。同时必须包含有效的 `iat` 和 `exp`，两者均为 Unix 时间戳（单位为秒），分别表示签发时间和过期时间，且 `exp` 必须晚于 `iat`。

    以下为Lark应用示例，仅用于说明格式：

    ```json
    {
      "iss": "<CLIENT_ID>",
      "sub": "<CLIENT_ID>",
      "aud": "accounts.larksuite.com",
      "iat": 1700000000,
      "exp": 1700000300
    }
    ```

- 轮换密钥时，先添加新公钥，使用新私钥签名 Client Assertion，并确认能够成功获取访问凭证，再删除旧公钥。

- 删除公钥不会自动删除本地私钥文件或设备中的私钥，请根据本地安全策略单独清理。


# 常见错误

1. **公钥数量已达上限**

![Feishu Docs - Image.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/19ec343dcb9dbcdf7341f2627fc53367_nG2Af1B9Ul.png?height=1916&lazyload=true&maxWidth=500&width=3840)
![image 2.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/056a204e84c3f7f07e48377cf0aac537_VGYWwKTqTB.png?height=288&lazyload=true&maxWidth=500&width=1696)

2. **当前应用已关联企业无密钥认证，不再允许应用方发起公钥认证更新**

![Error message.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/4ad0b523570322e978cfaf534c6a6670_vGSGl8SuhZ.png?height=709&lazyload=true&maxWidth=500&width=1280)
![image 3.png](//sf16-sg.larksuitecdn.com/obj/open-platform-opendoc-sg/9a8b2d86ab40e9ae372d1a68d2a7e6b6_67CJjJ2uzX.png?height=280&lazyload=true&maxWidth=500&width=1698)




