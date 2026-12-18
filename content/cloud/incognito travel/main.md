攻击链路

## 漏洞根因总结

1. Cognito 默认策略：已认证用户有权更新自己的 email 属性；

2. 应用身份判断错误：依赖 email，而不是稳定唯一的 `sub`；
3. 应用邮箱匹配大小写不敏感；
4. 攻击者可以注册自有账号作为载体，修改邮箱后被系统识别为受害者。



### 侦察：访问站点、About 页面拿到目标邮箱

- 操作：打开前端 S3 静态网站，浏览 About 页面，拿到 `cory@hacksmarter.hsm`。
- 为什么：先确定攻击目标是谁，拿到目标标识；这个靶场没有给其他泄露渠道，目标信息就在页面公开位置。

目标是个静态网页托管在s3 bucket上

```
http://incognito-travel-frontend-464190673981.s3-website-us-east-1.amazonaws.com
```



发现有效账号

![](images/accb84ff098cd9a855fe1195ef4bdf4192fd33f7.png)

### 2. 登录页面用户名枚举，确认 Cory 账号真实存在

- 操作：先用不存在邮箱试登录，得到 “用户存在”；再用 `cory@hacksmarter.hsm` + 任意密码，返回 “只允许内部使用”。
- 为什么：区分两种报错，完成用户存在性枚举。如果用户不存在，后续邮箱替换接管这条路就走不通。

测试登录框回显,

已存在用户名

![](images/c001bc26a195f6bba574fc188d412bbddce290a9.png)



不存在用户名,返回的是已存在回显

![](images/ca8d43c64dc12a66b7a915eb44d0dd4befaff478.png)

测试登录表单默认给的用户名,说明这个也是个不存在的用户

![](images/22dce59955557d51a943d8a096868a0a0deb51a2.png)

### 3.注册自己可控的新账号

- 操作：走页面注册入口，新建账号
- 为什么：漏洞前提是 “已认证用户可以改自己邮箱”，所以我们需要一个自己完全控制、能拿到合法 access token 的身份作为跳板。

注册用户登录后台，查看登录的网站key

![](images/1094f2a4faeb45d14832c402040f8bf4f3859f50.png)





### 4.登录自建账号，从浏览器 LocalStorage 取出 access token

- 操作：登录后打开开发者工具，从本地存储拿到 Cognito access token。
- 为什么：`access token` 是调用 `cognito-idp` 修改用户属性的凭证；Cognito 用户池允许用户用自己的 access token 修改自身属性（默认配置）。

![](images/1fe84ac32b5339ed587a5504c7cca98f3c2e5cf4.png)

1. **Token** → 授权调用 Cognito IdP API（改属性、get-user）
2. **ID Token** → 认证前端 / 业务读用户身份信息
3. **AWS Access Key** → IAM，调用 AWS 服务权限





### 5.AWS CLI get-user，校验当前账号属性

- 操作：`aws cognito-idp get-user --access-token $TOKEN`。
- 为什么：确认 token 有效、当前是谁、属性结构正常，防止下一步改属性失败时不知道是 token 问题还是别的问题。

把token导入环境变量然后调用cognito-idp接口查当前用户信息

```bash
aws cognito-idp get-user --access-token $token
```

![](images/7707d23c4de5ad2a4b1ddd7c3ebbc2d270a43b35.png)

## 6.尝试利用忽略大小匹配接管cory账号

- 操作：调用 Cognito 接口更新自己账号的 email 为目标邮箱的大小写版本。

- 为什么： 

  - Cognito user pool：核验你输入的账号密码，确认登录成功，吐出 JWT给网站后端。它认出来：这是你注册的那条账号。（正常处理）
  - **业务（网站自己后端）**：拿到 JWT 之后，要决定 “给你看谁的页面”。它偷懒，不看令牌里那个固定不变的 `sub`，而是拿里面的邮箱去数据库查，并且比对的时候不区分大小写，于是把 Cory 的数据返回给你。（漏洞）

- 默认用户是小写cory，给我们的邮箱改为大写Cory

![](images/51fe5ed4dc1089eb719d7690c98a9675e944e34b.png)

```bash
aws cognito-idp update-user-attributes --access-token $token --user-attributes Name=email,Value=Cory@hacksmarter.hsm
```

![](images/b2e4f43e3be0ddc38a97169d7bbee623c13e93b9.png)



### 8.使用我们的密码 + 这个大小写邮箱登录，接管cory账户

- 操作：登录表单填 `Cory@hacksmarter.hsm` + 我们注册时设置的密码。
- 为什么：业务匹配邮箱时忽略大小写，数据库用我们的密码认证成功后，cognito把我们的账号识别成cory用户来授权返回页面，完成账号接管，

![](images/571c69ff5314f7d223385aca3e951d5797921ffc.png)

```bash
HSM{C0gnit0_Em4il_N0rmaliz4ti0n_FTW}
```


