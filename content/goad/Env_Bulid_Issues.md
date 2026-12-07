---
title: GOAD 环境搭建踩坑记录
---

# GOAD完整版 环境搭建踩坑记录：SQL Server 组件安装与 SSMS 卡死问题

## 背景

在 GOAD 靶场（two-forests / 双森林场景）里，SRV02（`CASTELBLACK`，`192.168.56.22`，子域 `north.sevenkingdoms.local` 的成员服务器）需要安装 SQL Server。

GOAD 的 Ansible 剧本会去微软官网自动下载 SQL Server 安装包，但这条链路经常失败（下载超时 / 校验失败），导致整台机器的配置流程中断。同时，剧本里安装 SSMS 的步骤会长时间卡死，把整个部署拖住。

于是这里采用"手工兜底"的方案：

1. 手动把 SQL Server Express 安装包下载到目标机；
2. 用 GOAD 自带的应答文件 `sql_conf.ini` 做无人值守安装；
3. 从 Ansible inventory 里把安装 SSMS 的步骤删掉，避免卡死。

---

## 一、手动安装 SQL Server Express

### 1.1 下载安装包

在能上网的机器上下载 SQL Server Express 2019（x64 英文版）：

```text
https://download.microsoft.com/download/7/c/1/7c14e92e-bdcb-4f89-b7cf-93543e7112d1/SQLEXPR_x64_ENU.exe
```

下载完成后放到 SRV02 的 `C:\setup\mssql\` 目录下（该目录同时也要存放 GOAD 提供的 `sql_conf.ini` 应答文件）。

### 1.2 先在本地解压安装包

`SQLEXPR_x64_ENU.exe` 是自解压包，直接静默跑它只会解压到默认目录，不方便指定配置。所以先手动解压，再用解压出来的 `setup.exe` 带应答文件安装：

```powershell
C:\setup\mssql\SQLEXPR_x64_ENU.exe /Q /X:C:\setup\mssql\media
```

解压后目录结构大致是：

```text
C:\setup\mssql\
├── sql_conf.ini        # GOAD 提供的无人值守应答文件
└── media\             # 解压出来的安装介质
    └── setup.exe
```

### 1.3 无人值守安装

```powershell
C:\setup\mssql\media\setup.exe /configurationfile=C:\setup\mssql\sql_conf.ini /IACCEPTSQLSERVERLICENSETERMS /QUIET
```

参数说明：

| 参数                            | 作用                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `/configurationfile=`           | 指定应答文件，里面的实例名、认证模式、服务账户、排序规则、TCP 端口等都是 GOAD 预设好的。**必须写绝对路径。** |
| `/IACCEPTSQLSERVERLICENSETERMS` | 静默安装时必须显式接受许可协议，否则直接退出。                                                               |
| `/QUIET`                        | 无界面安装，进度只写日志。                                                                                   |

安装日志默认在 `C:\Program Files\Microsoft SQL Server\<版本>\Setup Bootstrap\Log\` 下，失败时先看这份日志。

> 注意：`sql_conf.ini` 里的 SQL 服务账户/密码与 GOAD 剧本中定义的凭据是绑定的。如果不是从 GOAD 原版文件复制过来的，装完 SQL 也无法被后续攻击链利用（比如 `sql_svc` 相关的利用），需要自己同步改剧本里的变量。

---

## 二、连接 SRV02 并安装 SSMS（可选）

GOAD 里 SRV02 的本地/域管理员凭据可以直接用 WinRM 登录：

```bash
evil-winrm-py -i 192.168.56.22 -u 'NORTH\Administrator' -p 'NgtI75cKV+Pu'
```

SSMS（SQL Server Management Studio）只是图形化管理工具，**对 GOAD 的攻击链没有作用**，纯为了方便手动检查数据库。安装方式：

```powershell
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -UseBasicParsing -Uri "https://aka.ms/ssmsfullsetup" -OutFile C:\setup\mssql\SSMS-Setup-ENU.exe
(Get-Item C:\setup\mssql\SSMS-Setup-ENU.exe).Length
```

下载到本地后执行静默安装：

```powershell
Start-Process "C:\setup\mssql\SSMS-Setup-ENU.exe" -ArgumentList '/install','/quiet','/norestart' -Wait
```

`$ProgressPreference = 'SilentlyContinue'` 是为了绕过 PowerShell 5.1 下载大文件时的进度条渲染，否则 `Invoke-WebRequest` 会慢上几倍甚至卡住。

---

## 三、从 Ansible 剧本中移除 SSMS 安装步骤

**问题现象**：GOAD 部署脚本跑到安装 SSMS 那一步会长时间卡死（SSMS 安装器在无交互环境下的已知行为），导致整个 provisioning 永远结束不了。

**解决**：直接把 `[mssql_ssms]` 组里的 SRV02 从 inventory 中删掉，剧本就不会给这台机器下发 SSMS 安装任务。

操作前先确认当前内容：

```bash
grep -n -A5 "\[mssql_ssms\]" ad/GOAD/data/inventory
```

从该组中删除 `srv02` 这一行（删除范围从 `[mssql_ssms]` 开始，到下一个组头 `[` 之前为止）：

```bash
sed -i '/\[mssql_ssms\]/,/^\[/{/^srv02$/d}' ad/GOAD/data/inventory
```

再次确认结果：

```bash
grep -n -A5 "\[mssql_ssms\]" ad/GOAD/data/inventory
```

几点说明：

- 用的是 `ad/GOAD/data/inventory` 路径，**执行时工作目录需要在 Ansible 项目根目录**，否则 sed 会因找不到文件而静默失败（sed 不报错不退出，容易以为改成功了，所以务必复查 grep 输出）。
- 只删除精确匹配 `^srv02$` 的行，不会误伤同组其它主机或带缩进的其它内容。
- 更稳妥的替代做法是直接编辑文件，把这个主机名注释掉（`#srv02`），需要恢复时改回来即可。

---

## 四、排查清单

| 现象                        | 可能原因                                                               | 处理方式                                                  |
| --------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------- |
| 剧本卡在下载 SQL 安装包     | 微软 CDN 下载超时                                                      | 按第一节手动下载并用 `setup.exe /configurationfile=` 安装 |
| `setup.exe` 一闪而过，没装  | 缺 `/IACCEPTSQLSERVERLICENSETERMS`，或 `sql_conf.ini` 路径不是绝对路径 | 补全参数，检查 ini 路径                                   |
| 装完 SQL 但攻击链打不通     | `sql_conf.ini` 与剧本里预期的服务账户/密码不一致                       | 使用 GOAD 原版 ini，或同步修改剧本变量                    |
| 部署一直不结束              | SSMS 安装器挂起                                                        | 按第三节从 inventory 删掉该主机                           |
| `sed` 跑完 inventory 没变化 | 工作目录不对，相对路径没找到文件                                       | `cd` 到项目根目录后重跑，并用 grep 复查                   |
