# 安徽大学校园网助手

适配安徽大学新版校园网认证，提供 Windows 10 / 11 和 Android 8 及以上版本。

- [下载 Windows v1.3.1](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/tag/windows-v1.3.1)
- [下载 Android v1.0.4](https://github.com/fatguy0928/AHU-Campus-Network-Helper/releases/tag/v1.0.4)（Android 8 及以上）

程序图标使用[安徽大学官网发布的校徽](https://www.ahu.edu.cn/_upload/article/images/45/88/cc4b58214d3eb0f7214755ac5d18/e9c35651-9625-423c-957b-0f1cd5bf1cfc.jpg)，生成 16、24、32、48、64、128、256 像素的 Windows 图标资源。

## Windows 使用

1. 先连上ahu.portal，或插上校园网网线。
2. 双击 `AHU-Campus-Helper-Windows-v1.3.1.exe`，输入与学校网页相同的账号和密码。
3. “记住账号和密码”默认勾选。点击「连接」时，程序使用 Windows DPAPI 为当前 Windows 用户加密保存凭据。
4. 下次启动会自动填入。取消勾选会立即删除保存文件；“清除已保存信息”会同时清空输入框。
5. 初始状态点击「连接」。失败、超时或取消后，界面会切换到「重试」；重试会重新读取当前校园网 IP。修改账号或密码后会切回「连接」。
6. 请求处理中可以「取消」。如果认证请求已经发出，取消只停止等待，不会注销已建立的校园网连接。
7. 「开机自启动」默认关闭。勾选后，当前 Windows 用户登录时会打开软件；取消勾选即可关闭。
8. 「启动软件后自动连接」默认关闭。先勾选「记住账号和密码」并连接一次，再开启此项。之后每次打开软件会使用保存的凭据执行一次连接；失败、超时或取消后可手动重试。
9. 两个选项独立保存。要开机后自动连接，请同时开启它们。没有可用的保存凭据时会提示先保存，等待手动操作。

无需安装 Python，无需管理员权限，依赖 Windows 10/11 自带的 .NET Framework（4.5 或更高）。建议把 EXE 放到固定文件夹后再开启自启动；以后移动或重命名 EXE 时，取消并重新勾选「开机自启动」，以更新路径。

## Windows 升级

关闭旧版后打开新版 EXE 即可。原来保存的账号密码可以继续使用。若更换 EXE 路径且之前已开启开机自启动，请取消并重新勾选「开机自启动」。

开机时校园 Wi-Fi 或网线尚未就绪，自动连接可能失败；连接校园网后点击「重试」即可。

## Android 使用

1. 下载并安装 `AHU-Campus-Helper-Android-v1.0.4.apk`。可以直接覆盖安装 v1.0.3。
2. 连接校园 Wi-Fi，打开应用，输入学校认证账号和密码后点击「连接」。可以保持移动数据开启，即使系统默认选用蜂窝网络，应用的认证请求和联网检测也会走已连接的 Wi-Fi。
3. 失败、超时或取消后，确认手机仍连接校园 Wi-Fi，再点击「重试」。若学校要求额外验证，请使用系统的 Wi-Fi 登录提示进入官方认证页。

## 状态含义

- **已连接**：网关接受认证，且联网检测返回了预期内容。
- **认证已接受 · 待确认外网**：网关接受认证或报告已在线，但外网检测未通过。可以打开普通网页确认。
- **连接未成功 / 连接超时**：检查 Wi-Fi/网线、账号密码，再点击重试；也可使用「打开学校网页登录」。

单个网络请求的超时上限为 8 秒。一次连接可能包含认证页读取、配置读取、登录和外网检测，因此总耗时可能超过 8 秒。软件不会在失败后循环提交密码。

## 适配与验证

新版从学校认证页获取当前设备的校园网 IP，读取当前门户配置，再提交认证。已用学校返回的页面和配置验证请求格式。真实账号登录和红米 K80 实机仍待验证。

## 数据处理

账号密码不会写入日志。勾选“记住账号和密码”后，密文保存在 `%LOCALAPPDATA%\AHU Campus Helper\credentials.dat`，由 Windows DPAPI 绑定当前 Windows 用户；取消勾选或点击清除即可删除。登录遵循学校现有 HTTP 接口；登录请求不自动跟随重定向。
外网连通检测访问微软 www.msftconnecttest.com/connecttest.txt，不携带账号密码。
自动连接选项保存在 `%LOCALAPPDATA%\AHU Campus Helper\settings.json`，只包含开关，不包含账号密码。
勾选「开机自启动」时，在 `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` 写入本软件自己的 `AHU Campus Helper` 值，仅包含带引号的 EXE 完整路径。取消勾选只移除这一项；打开软件读取设置时不会添加或修改启动项。
程序自身请求直接访问网络，不修改 Windows 代理、网卡或计划任务。

## 仓库中的 Windows 源码构建与测试

Windows PowerShell 中执行：

    .\build.ps1
    .\test.ps1

编译产物在 dist；测试产物在 test-results。测试账号和密码为虚构数据。测试网络服务器仅监听本机回环地址。
源码使用系统 .NET Framework 的 csc.exe，不需要下载依赖。

## GitHub 参考

以下项目用于研究安大认证方式；Windows 版为独立编写的 C# 实现，没有附带或运行这些仓库的脚本、安装器。

- [C01in-0/AHU_AutoLogin](https://github.com/C01in-0/AHU_AutoLogin)：安徽大学 Dr.COM / ePortal 登录接口说明。
- [Biubush/AutoNet4AHU](https://github.com/Biubush/AutoNet4AHU)：安徽大学图形界面登录工具及认证参数示例。

参考日期：2026-09-14
