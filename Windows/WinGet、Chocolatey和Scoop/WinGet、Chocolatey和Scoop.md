# WinGet、Chocolatey和Scoop
## 一、三者定位与核心区别

|        维度        |                WinGet                |          Chocolatey          |            Scoop            |
| :----------------: | :----------------------------------: | :--------------------------: | :-------------------------: |
|       出品方       |               微软官方               |          第三方社区          |         第三方社区          |
|      核心定位      |        日常软件管理，系统集成        |      全能型，企业级部署      |    开发者工具，绿色便携     |
| 是否需要管理员权限 |               部分需要               |           通常需要           |    不需要（默认用户级）     |
|      安装路径      | 跟随原安装程序（`Program Files` 等） | 系统级（`Program Files` 等） |    用户目录（`~\scoop`）    |
|    是否写注册表    |                  是                  |              是              |          几乎不写           |
|     软件库规模     |              3000-5000+              |            9000+             | 3000+（可通过 bucket 扩展） |
|     多版本管理     |                不支持                |          需额外配置          |  原生支持（`scoop reset`）  |
|      适合人群      |        普通用户、追求系统原生        |   企业运维、需要最全软件库   |   开发者、极客、低配设备    |

## 二、安装方式详解
### 1. WinGet
> WinGet 已内置于 Windows 11 和 Windows 10（1809 及以上版本），无需额外安装。

验证是否已安装：
```powershell
winget --version
```

如果未安装：
```powershell
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
```

### 2. Chocolatey
必须以管理员身份运行 PowerShell，执行以下命令：

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### 3. Scoop
无需管理员权限，打开普通 PowerShell 执行：
```powershell
# 第一步：设置执行策略（仅需一次）
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

# 第二步：安装 Scoop
irm get.scoop.sh | iex
```

## 三、常用命令详解
### 1. WinGet 常用命令
```powershell
# 搜索软件
winget search <关键词>
# 示例：winget search firefox

# 安装软件
winget install <软件ID>
# 示例：winget install Microsoft.VisualStudioCode

# 静默安装（无交互）
winget install <软件ID> --silent

# 指定版本安装
winget install <软件ID> --version <版本号>

# 指定安装范围（用户级/系统级）
winget install <软件ID> --scope user
winget install <软件ID> --scope machine

# 指定安装路径（仅为建议值，受安装器限制）
winget install <软件ID> --location D:\Apps

# 更新指定软件
winget upgrade <软件ID>

# 更新所有软件
winget upgrade --all

# 卸载软件
winget uninstall <软件ID>

# 列出已安装软件
winget list

# 导出/导入配置（备份软件清单）
winget export --output config.json
winget import --file config.json
``` 
### 2. Chocolatey 常用命令
```powershell
# 搜索软件
choco search <关键词>
# 示例：choco search notepad

# 安装软件
choco install <软件名>
# 示例：choco install notepadplusplus

# 自动确认（跳过 Y/N 提示）
choco install <软件名> --yes

# 更新指定软件
choco upgrade <软件名>

# 更新所有软件
choco upgrade all

# 卸载软件
choco uninstall <软件名>

# 列出已安装软件
choco list --local-only
```

### 3. Scoop 常用命令
```powershell
# 搜索软件
scoop search <关键词>

# 安装软件（用户级，无需管理员）
scoop install <软件名>
# 示例：scoop install 7zip

# 全局安装（需要管理员权限）
scoop install <软件名> --global

# 更新 Scoop 自身
scoop update

# 更新所有软件
scoop update *

# 更新指定软件
scoop update <软件名>

# 卸载软件
scoop uninstall <软件名>

# 列出已安装软件
scoop list

# 添加软件仓库（bucket）
scoop bucket add <仓库名>
# 常用仓库：
scoop bucket add extras      # GUI 软件（VS Code 等）
scoop bucket add versions    # 多版本软件
scoop bucket add java        # 各种 JDK
scoop bucket add nerd-fonts  # 编程字体

# 切换软件版本（多版本管理核心命令）
scoop reset <软件名>

# 清理旧版本
scoop cleanup *

# 查看命令实际路径
scoop which <命令名>

# 锁定版本（防止自动更新）
scoop hold <软件名>
```

## 四、优缺点总结
### WinGet
- 优点：微软官方出品，系统内置无需安装；与 Microsoft Store 生态打通；命令简洁；支持导出/导入配置。
- 缺点：软件库相对较小；部分软件需要管理员权限；不支持多版本管理；安装路径受原安装器限制。

### Chocolatey
- 优点：软件库最全（9000+），几乎覆盖所有 Windows 软件；支持企业级批量部署和私有源；社区成熟，文档完善。
- 缺点：需要管理员权限；会写注册表，系统侵入性较高；高级功能需付费订阅；安装过程相对复杂。

### Scoop
- 优点：无需管理员权限；绿色便携，不写注册表；多版本管理原生支持；Shim 机制让 PATH 保持干净；整个用户目录可复制迁移。
- 缺点：软件库最小，日常办公软件覆盖率低；纯命令行操作，对新手门槛高；主要面向开发者和 CLI 工具。

## 五、选择建议
> 最佳实践是组合使用，而不是只选一个：

|                    场景                    |                  推荐工具                   |
| :----------------------------------------: | :-----------------------------------------: |
|   日常办公软件（Chrome、VS Code、QQ 等）   |      **WinGet** （系统自带，开箱即用）      |
| 开发工具链（Git、Python、Node.js、JDK 等） |      **Scoop**（多版本切换、环境干净）      |
|       企业批量部署、需要最全软件覆盖       |               **Chocolatey**                |
|          不想记命令、偏好图形界面          | **UniGetUI**（统一管理以上三者的 GUI 前端） |

一个典型的 Windows 11 开发者工作流：
```powershell
# 用 WinGet 装日常软件
winget install Google.Chrome Microsoft.VisualStudioCode

# 用 Scoop 装开发环境
scoop install git python nodejs openjdk17
scoop bucket add extras
scoop install extras/vscode
```
这样既能享受 WinGet 的系统集成便利，又能获得 Scoop 的干净开发环境，互不冲突。
