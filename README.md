# 安徽大学校园网助手

适用于安徽大学校园网的非官方认证工具，支持 Windows 电脑和 Android 手机、平板。请先连接校园 Wi-Fi（如 `ahu.portal`），Windows 也可以使用校园网网线。

## 下载

| 平台 | 安装文件 | 更新说明 | 对应版本源码 |
| --- | --- | --- | --- |
| Windows 10 / 11 | [下载 Windows v1.4.1 EXE](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/download/windows-v1.4.1/AHU-Campus-Helper-Windows-v1.4.1.exe) | [Windows 发布页](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/tag/windows-v1.4.1) | [Windows 工程 ZIP](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/download/windows-v1.4.1/AHU-Campus-Helper-Windows-v1.4.1-source.zip) |
| Android 8.0 及以上 | [下载 Android v1.2.1 APK](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/download/android-v1.2.1/AHU-Campus-Helper-Android-v1.2.1.apk) | [Android 发布页](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/tag/android-v1.2.1) | [Android 工程 ZIP](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/download/android-v1.2.1/AHU-Campus-Helper-Android-v1.2.1-source.zip) |

直接使用请下载 EXE 或 APK。需要编译时，请下载表格里的对应工程。GitHub 自动生成的 Source code 压缩包是标签所指的仓库快照。

## 第一次连接

1. 接入校园网，输入和学校认证网页相同的账号、密码。若账号带有运营商后缀，请一并输入。
2. 点击「连接」。外网检测通过后，顶部会显示「已连接」。
3. 失败、超时或取消后，原按钮会变为「重新连接」。再次点击会重新读取认证页面和当前校园网 IP。修改账号或密码后，按钮恢复为「连接」。

请求进行时可点击「取消」停止等待。若认证已经发出，取消不会注销已建立的连接。展开「连接记录」可以查看详细过程。

## Windows v1.4.1

本版修复了窗口刷新后按钮、开关和密码框出现残影或文字重叠的问题。

- **运行与升级**　关闭旧版，把新版 EXE 放到固定目录后双击运行。无需安装 Python 或使用管理员权限。已保存的账号密码可以继续使用。
- **快捷键**　在输入框按 Enter 连接，按 Esc 取消等待。
- **开机自启动**　当前 Windows 用户登录后自动打开软件。如果 EXE 的位置或文件名变了，请在新版里关闭再开启这个选项，更新启动路径。
- **启动后自动连接**　勾选「记住账号和密码」并连接一次，再开启此项。每次启动只尝试一次。如果开机时网络还没就绪，接入校园网后可点击「重新连接」。

两个启动选项默认关闭，分别保存。希望开机后自动认证时，请同时开启两项。

## Android v1.2.1

使用同一签名的旧版可以直接覆盖安装，无需卸载。移动数据可保持开启。应用通过已连接的校园 Wi-Fi 发起认证并检测外网，外部浏览器的网络由系统选择。

### 桌面一键连接

1. 勾选「记住账号和密码」，手动连接一次。已有保存信息时可跳过这一步。
2. 点击「添加桌面快捷图标」，在系统弹窗中确认。连上校园 Wi-Fi 后，点击桌面的「连接校园网」即可认证，无需打开登录表单。
3. 如果 5 秒后仍未收到桌面确认，先检查桌面是否已有图标。小米或红米手机可点击「应用设置」，在「其他权限」或「权限管理」中查找并允许「创建桌面快捷方式」，返回后重试。菜单名称因系统版本而异。

支持快捷操作的桌面也可以长按应用图标，选择「连接校园网」。想查看最近一次桌面操作的结果和时间，可点「添加小组件」，或长按桌面空白处，在小组件列表里选择「安大校园网 · 一键连接」。组件显示上次结果，网络状态可能已发生变化。

### 启动后自动连接

默认关闭。保存账号后打开此开关，下次从应用图标全新启动时会尝试一次。切回已运行的应用、旋转屏幕或切换 Wi-Fi 都不会自动重复提交。桌面快捷操作和启动开关可以单独使用。应用仅在桌面认证期间使用短时前台服务，任务结束后退出。

## 连接问题

| 现象 | 处理方法 |
| --- | --- |
| 外网待确认 | 网关已接受认证，但联网检测未通过。请打开普通网页确认。 |
| 连接未成功或超时 | 检查校园 Wi-Fi、网线和账号信息，展开「连接记录」查看原因，再尝试重新连接。 |
| 网页需要验证码或认证页面发生变化 | 点击「学校网页登录」，或使用系统的 Wi-Fi 登录提示完成认证。 |

单次连接可能需要读取页面、获取配置、提交认证并检测外网，整个过程可能超过 8 秒。失败后不会循环提交密码。

## 数据与隐私

请仅在可信的校园网络上使用。学校认证接口使用 HTTP，本机加密保存无法保护 HTTP 传输。公共设备上请关闭「记住账号和密码」。

- **Windows** 默认勾选记住。使用当前用户的 Windows DPAPI 加密保存到 `%LOCALAPPDATA%\AHU Campus Helper\credentials.dat`。自动连接开关保存在同目录的 `settings.json`。开机自启动仅在当前用户的 `Software\Microsoft\Windows\CurrentVersion\Run` 下写入程序路径，不修改代理、网卡或计划任务。
- **Android** 默认不记住。凭据使用 Android Keystore 加密，桌面入口不保存账号密码。取消勾选会删除已保存的凭据并关闭启动后自动连接。
- 两端均可点击「清除保存信息」删除本机保存的凭据并清空输入框。外网检测不携带账号密码。反馈问题前请遮挡截图中的账号和网络信息。

## 构建与测试

- **Windows**　在 Windows 工程目录中用 PowerShell 执行 `.\build.ps1` 编译，执行 `.\test.ps1` 测试。依赖系统 .NET Framework 编译器，输出目录分别为 `dist` 和 `test-results`。
- **Android**　用 Android Studio 打开 Android 工程，安装 SDK 36 并完成 Gradle 同步。执行 `gradlew.bat assembleDebug` 构建调试包。发布签名配置见工程内的 README。

## 致谢与声明

本项目由个人独立开发，与安徽大学官方无隶属或背书关系。[安徽大学校徽](https://www.ahu.edu.cn/_upload/article/images/45/88/cc4b58214d3eb0f7214755ac5d18/e9c35651-9625-423c-957b-0f1cd5bf1cfc.jpg)仅用于识别适用学校，相关权利归原权利人所有。

认证方式参考了 [C01in-0/AHU_AutoLogin](https://github.com/C01in-0/AHU_AutoLogin) 和 [Biubush/AutoNet4AHU](https://github.com/Biubush/AutoNet4AHU)。Windows 版采用 C# 独立实现，未附带或运行这些项目的脚本或安装器。
