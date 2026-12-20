# 桌面图标坞（DesktopDock）

把桌面快捷方式变成图片里那样的一排悬浮图标，显示在桌面底部中央；图标坞只出现在桌面图层，被其他应用窗口遮挡，不会盖在聊天窗口、浏览器等应用上面。默认隐藏原来的桌面图标，让桌面只留下这排精挑细选的应用。右侧有两个按钮：

- **选择按钮**（四个小方块）：打开“选择应用”面板，勾选要显示的应用、调整顺序。
- **桌面按钮**（显示器图标）：一键隐藏 / 恢复原来的桌面图标。恢复时位置和排列保持原样（只是把桌面图标重新显示出来，不会移动或重排）。

![图标坞效果](screenshot-dock.png)

![选择应用面板](screenshot-picker.png)

## 当前状态

已经打包并安装为独立应用（v1.1.0），正在运行：

- 程序位置：`%LOCALAPPDATA%\Programs\DesktopDock\DesktopDock.exe`
- 开始菜单应用：`开始菜单 → 桌面图标坞`（带 `--picker` 参数，打开后直接弹出“选择应用”面板；没在运行时也会顺带启动图标坞）。
- 系统托盘图标：运行后在右下角通知区域（Windows 11 默认可能收在 `^` 里）出现“桌面图标坞”图标。左键单击打开选择应用面板；右键弹出应用菜单（选择应用、隐藏/显示桌面图标、开机自启、重置位置、退出），不用先显示桌面。
- Windows“设置 → 应用 → 已安装的应用”里登记为“桌面图标坞 1.1.0”，带应用图标、版本、发布者，可以正常卸载。
- 开机自动启动已开启（`HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 下的 `DesktopDock` 值）。
- 当前已选 8 个应用（可在面板中随时修改）。
- 当前桌面图标由图标坞隐藏；退出图标坞时会自动恢复。
- 图标坞固定在桌面图层：按 `Win+D` 显示桌面时它就出现，切回任何应用窗口就被遮挡，不会浮在其他窗口上面。
- 已提供可分发安装包：`dist\release\DesktopDock-Setup-1.1.0.exe`（单文件安装程序，内嵌程序本体）和 `dist\release\DesktopDock-v1.1.0-win.zip`（安装程序 + 使用说明 + 截图 + 本文档），可在其他 Windows 10 / 11 电脑上直接安装，无需管理员权限。
- 已制作纯静态下载页：`download-page\index.html`（含应用介绍、界面截图、安装包 / 压缩包下载和 SHA-256 校验），可直接双击离线打开，或把整个 `download-page` 文件夹上传到任意静态托管；已打包为 `dist\release\DesktopDock-DownloadPage.zip`（解压后双击 `index.html` 即可）。

> 联想电脑管家可能会弹出“DesktopDock 试图开机启动，可能拖慢开机速度”的提示。这是正常的启动项提醒，需要开机自启时点“允许”即可（点“阻止”会关闭本程序的开机自启，但不影响手动使用）。

## 使用方法

### 图标坞

- **单击图标**：启动对应的桌面快捷方式 / 程序（等同双击桌面上的图标）。
- **按住图标拖动**：移动整个图标坞（也可以按住半透明底座拖动）。位置会记住；把它拖到别的屏幕边缘也可以。
- **右侧四格按钮**：打开选择面板。
- **右侧显示器按钮**：隐藏 / 显示原始桌面图标。按钮提示和右键菜单会随当前状态变化。
- **右键图标坞**：打开菜单，可执行
  - 选择显示的应用…
  - 隐藏桌面图标 / 显示全部桌面图标
  - 启动时隐藏桌面图标（开关）
  - 开机自动启动（开关）
  - 重置图标坞位置
  - 退出桌面图标坞（退出时恢复桌面图标）
- 图标悬停会轻微放大并显示应用名称；最多显示 8 个应用。

### 选择应用面板

- **左侧“桌面快捷方式”**：列出桌面上所有快捷方式（用户桌面 + 公共桌面，包含 `.lnk`、`.url`、`.exe` 等），点击整行即可勾选 / 取消。最多同时显示 8 个应用，超过时会提示。
- **右侧“显示顺序”**：显示已选应用，可上移、下移或移除；图标坞会实时刷新。
- **右侧“设置”**：
  - **显示半透明底座**（默认关）：给图标排加一层圆角暗色底板；默认无底板，更接近参考图。开启后在桌面空白处也可以按住底座拖动。
  - **启动时隐藏桌面图标**（默认开）：启动时隐藏原始桌面图标；关闭后启动时不会隐藏。
  - **开机自动启动**（默认开）。
- **Esc** 或右上角 × 或 **完成** 都可以关闭面板。所有改动即时生效并保存。
- 图标坞没有“始终置顶”选项：它始终只在桌面图层显示，选择面板则会浮在最前面方便设置。

### 托盘图标与开始菜单

- **左键单击托盘图标**：打开“选择应用”面板。
- **右键单击托盘图标**：打开与“右键图标坞”相同的菜单，在任何窗口前都能直接操作。
- **开始菜单 → 桌面图标坞**：直接打开“选择应用”面板。可以在开始菜单里右键它，固定到“开始”屏幕或任务栏，用起来和普通应用一样。
- 如果托盘图标没显示，点任务栏右下角的 `^` 展开隐藏的图标。

## 卸载与命令行

- **卸载**：打开 Windows“设置 → 应用 → 已安装的应用”，找到“桌面图标坞”点“卸载”；或者在终端运行：

  ```powershell
  & "$env:LOCALAPPDATA\Programs\DesktopDock\DesktopDock.exe" --uninstall
  ```

  卸载程序会先让正在运行的图标坞正常退出并恢复桌面图标，再删除开机启动项、开始菜单快捷方式、App Paths 登记、卸载注册表项、`%APPDATA%\DesktopDock` 配置/日志以及安装目录。加 `--silent` 可以静默卸载（不弹提示框）。
- 卸载只删除程序自身，不会移动、删除或修改你桌面上的任何快捷方式。
- 卸载会一并清除配置；重新安装后会回到首次运行的默认状态（自动挑选 5 个常用应用）。
- 命令行参数：
  - `--picker`：直接打开“选择应用”面板（开始菜单快捷方式使用）。
  - `--exit`：让正在运行的图标坞正常退出并恢复桌面图标（等价于菜单里的“退出桌面图标坞”）。
  - `--uninstall`、`--uninstall --silent`：卸载 / 静默卸载。

## 配置文件与日志

- 配置：`%APPDATA%\DesktopDock\config.json`
- 日志：`%APPDATA%\DesktopDock\dock.log`

常用配置项（直接编辑 config.json 前请先退出图标坞）：

| 字段 | 说明 |
| --- | --- |
| `Apps` | 显示的应用快捷方式完整路径，顺序即显示顺序 |
| `HasPosition` / `Left` / `Top` | 是否记住拖动后的位置及坐标（WPF 设备无关像素） |
| `AlwaysOnTop` | 保留的兼容字段，固定为 `false`，已不生效（图标坞只在桌面显示） |
| `DockBackground` | 是否显示半透明底座 |
| `AutoHideDesktop` | 启动时是否隐藏桌面图标 |
| `AutoStart` | 是否开机自动启动 |
| `IconSize` | 图标边长（32–96，默认 48） |

如果图标坞被拖到屏幕外找不到了：右键菜单不可用的话，退出程序后删除 config.json 里的 `"HasPosition": true` 再启动；或者直接删除 config.json 重新生成默认配置。

## 构建

无需 Visual Studio 或 .NET SDK，利用 Windows 自带的 .NET Framework 4.x 编译器即可（Win10 / Win11 x64 自带）：

```powershell
# 只构建到 dist\DesktopDock.exe
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1

# 构建并覆盖安装到 %LOCALAPPDATA%\Programs\DesktopDock\DesktopDock.exe，
# 同时创建“开始菜单 → 桌面图标坞”快捷方式并在“已安装的应用”里登记卸载信息
# 覆盖前需要先退出正在运行的图标坞：
#   & "$env:LOCALAPPDATA\Programs\DesktopDock\DesktopDock.exe" --exit
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Install
```

可选：用 `python tools\make_app_icon.py`（需要 Pillow）重新生成 `assets\app.ico`。

## 分发与安装包

生成可发给其他电脑的安装包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\package.ps1
```

脚本会先构建程序，再把程序本体和安装界面编译成一个单文件安装程序 `DesktopDock-Setup-1.1.0.exe`（约 150 KB，内嵌 `DesktopDock.exe`，不依赖网络或其他文件），并打包成：

- `dist\release\DesktopDock-Setup-1.1.0.exe`：单文件安装程序，可直接发给别人。
- `dist\release\DesktopDock-v1.1.0-win.zip`：包含安装程序、`使用说明.txt`、本 README 和两张界面截图，方便一起发送。

安装程序的行为：

- 双击后出现深色安装界面，点“安装”即可；默认勾选“安装完成后运行桌面图标坞”。
- 安装到当前用户目录 `%LOCALAPPDATA%\Programs\DesktopDock`，不需要管理员权限。
- 如果图标坞正在运行，会先让它正常退出（恢复桌面图标），再覆盖并重新启动，保留原配置。
- 自动创建开始菜单快捷方式、托盘入口、开机自启项、“已安装的应用”卸载项和 `App Paths` 登记。
- 安装程序没有数字签名，其他电脑第一次运行可能出现“Windows 已保护你的电脑”提示，点“更多信息 → 仍要运行”即可。
- 静默安装（测试 / 批量部署用）：`DesktopDock-Setup-1.1.0.exe --silent`（加 `--no-run` 可安装后不启动）；安装错误日志在 `%TEMP%\DesktopDock-Setup-error.log`。
- 目标电脑需要 Windows 10 / 11（64 位）自带的 .NET Framework 4.8；不需要安装 Python、VS 或 .NET SDK。

## 下载页（网页版下载程序）

`download-page\index.html` 是一个纯静态的下载页，不依赖任何外部字体、CDN 或后端服务。页面包含：

- 首屏介绍和两个下载按钮（单文件安装程序 / 完整压缩包，当前约 143 KB / 636 KB）；
- 功能说明、两张真实界面截图、下载区的 SHA-256 校验值与一键复制按钮；
- 三步使用说明、常见问题（可折叠）、使用说明与 README 的查看链接。

使用方式：

- 自己预览：直接双击 `download-page\index.html`。
- 发给别人：把 `dist\release\DesktopDock-DownloadPage.zip` 发过去，对方解压后双击 `index.html`；或者把整个 `download-page` 文件夹上传到任意静态网站空间（GitHub Pages、Cloudflare Pages、Netlify、对象存储、学校服务器等），把网址发给别人。页面内的安装包、截图等全在 `assets\` 里，上传时不要只传 `index.html`。
- 重新打包后同步下载页资源：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\package.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\package-page.ps1
```

`package-page.ps1` 会把最新的安装程序、发布 zip、`使用说明.txt`、README 和截图同步到 `download-page\assets`，校验页面上的 SHA-256 是否与当前安装包一致，并生成 `dist\release\DesktopDock-DownloadPage.zip`。如果版本号、文件大小或校验值变了，请同步修改 `index.html` 里对应的文字，否则脚本会给出警告并以非零状态退出。

## 目录结构

```
desktop-dock\
  src\                  C# 源码（C# 5 语法，WPF）
    App.cs              入口、单实例、配置初始化、选择面板调度
    TrayIcon.cs         系统托盘图标和托盘菜单（WinForms NotifyIcon）
    Uninstaller.cs      卸载逻辑（--uninstall / --silent）
    AppConfig.cs        JSON 配置模型与读写
    DockWindow.cs       悬浮图标坞主窗口、拖动、右键菜单、桌面图标切换
    PickerWindow.cs     “选择应用”面板
    DesktopIcons.cs     通过桌面 SysListView32 隐藏 / 显示原桌面图标
    DesktopItems.cs     枚举桌面快捷方式并启动
    IconLoader.cs       .lnk / .url / .exe 图标解析与加载（Shell 图像工厂）
    Ui.cs               深色样式资源与绘图辅助
    Log.cs              日志（%APPDATA%\DesktopDock\dock.log）
    AssemblyInfo.cs
  installer\
    Setup.cs            安装程序界面与安装逻辑（WinForms，C# 5）
    使用说明.txt         随压缩包附带的图文说明
  assets\
    app.ico             程序图标
    app.manifest        DPI 感知清单（高 DPI 下界面清晰）
  tools\make_app_icon.py
  build.ps1
  package.ps1           生成单文件安装程序与发布 zip
  package-page.ps1      同步下载页资源并打包下载页
  download-page\
    index.html          纯静态下载页（介绍、截图、下载、校验、FAQ）
    下载页说明.txt       下载页的本地预览 / 上传 / 更新说明
    assets\             安装包、桌面版 zip、说明、截图、图标（页面用到的全部文件）
  dist\DesktopDock.exe  构建产物
  dist\DesktopDock-Setup-1.1.0.exe  发布用单文件安装程序
  dist\release\         发布目录（DesktopDock-v1.1.0-win.zip、DesktopDock-DownloadPage.zip、DesktopDock-Setup-1.1.0.exe）
  screenshot-*.png      界面截图
```

## 实现说明与注意事项

- 隐藏桌面图标不是修改注册表或移动图标：通过找到桌面的 `SHELLDLL_DefView → SysListView32 (FolderView)` 窗口并调用 `ShowWindow` 来隐藏 / 显示，因此原始排列、自动排列设置都不受影响，恢复时就是原来的桌面。退出图标坞（右键 → 退出）会恢复桌面图标。
- 如果遇到桌面图标被隐藏、但图标坞异常退出（例如任务管理器结束进程）的情况，在桌面空白处右键 → 查看 → 显示桌面图标，或者重新启动图标坞后点显示器按钮即可恢复。
- 图标坞关闭时（右键 → 退出）不会阻止已启动的应用；它只是快捷启动器。
- 程序需要 .NET Framework 4.x 与 WPF（Windows 10 / 11 默认可用）。
- “只在桌面显示”通过把图标坞窗口设为桌面宿主窗口（包含 `SHELLDLL_DefView` 的 `Progman` 窗口）的附属窗口，并加上 `WS_EX_NOACTIVATE`、启动后延迟把 Z 序降到桌面正上方实现；因此 `Win+D` 显示桌面时它自然出现，切换回其他应用时它在所有普通窗口之下，点击图标也不会把它激活到最前面。拖动是自行处理的鼠标位移，不依赖窗口激活。
- 启动项写在当前用户注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`，不需要管理员权限。
- 托盘图标使用 WinForms 的 `NotifyIcon`（WPF 没有内置托盘 API），与 WPF 共用同一个 UI 线程；左键打开选择面板，右键菜单与桌面图标的右键菜单等价。
- 开始菜单快捷方式、`HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\DesktopDock` 卸载登记和 `HKCU\Software\Microsoft\Windows\CurrentVersion\App Paths\DesktopDock.exe` 都由 `build.ps1 -Install` 写入；`--uninstall` 会把这些以及 `%APPDATA%\DesktopDock` 全部清理，并在 1 秒后由 `cmd` 删除安装目录本身。
- 托盘/开始菜单/Windows 应用列表的展示图标来自 exe 嵌入的图标（`assets\app.ico`）；文件属性里的名称显示为“桌面图标坞”。
- 多显示器、不同缩放下按主屏工作区定位；拖动位置会被记住。如果显示器布局变化导致找不到，按上面的方法重置位置即可。
- 桌面快捷方式路径会随桌面图标一起读取；从桌面删掉某个快捷方式后，下次打开面板会自动把它从已选列表移除。
- 安装程序（`installer\Setup.cs`）用 WinForms 写成，避免再引入 WPF 资源；程序本体以 `/resource:dist\DesktopDock.exe,DesktopDock.Payload.exe` 嵌入安装程序，运行时释放到临时文件再复制到安装目录。开始菜单快捷方式通过原生 `IShellLinkW` 创建；安装程序只写当前用户的目录和 `HKCU` 注册表项，因此不需要管理员权限。安装前如果检测到图标坞在运行，会先调用已安装的 `DesktopDock.exe --exit` 让它恢复桌面图标并退出，再覆盖文件。
- 下载页是单文件 HTML（样式和脚本内联），图片、安装包全部走相对路径；没有外链字体或第三方脚本，断网也能完整显示和下载。页面上的两个 SHA-256 和文件大小是写死的；`package-page.ps1` 打包时会对比实际文件并给出警告，版本更新时记得一起改。页面本身没有统计、Cookie 或后端；部署到公网只需静态托管。
