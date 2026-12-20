# TurboDL 2.1

Windows 原生多线程下载器。块队列调度 + 多源聚合 + 精确限速，单文件 12 MB，免安装、零依赖。

> 先把一件事说清楚：**2.4GHz Wi-Fi 在物理上到不了 1 Gbps**。Wi-Fi 4/5/6 在 2.4GHz 的理论上限
> 分别是 300 / 574 / 688 Mbps，实际吞吐通常 150–500 Mbps。TurboDL 的目标不是突破物理，
> 而是让软件侧一个字节都不浪费——在本机回环 32 连接下实测 **1.47 Gbps**，说明瓶颈只在你的链路。

## 安装

| 方式 | 做法 |
|---|---|
| 免安装（推荐） | 下载 `TurboDL.exe`，放到任意可写目录，双击运行 |
| 便携包 | 解压 `TurboDL-2.1.0-portable.zip`，内含 GUI + 命令行两个 exe |
| 源码运行 | `python main.py`（需 Python 3.10+，无第三方依赖） |

首次运行 Windows SmartScreen 可能提示「未知发布者」，点「更多信息 → 仍要运行」即可（尚未购买代码签名证书）。
建议下载后核对 SHA256：

```
certutil -hashfile TurboDL.exe SHA256
```

## 四步上手

1. 双击 `TurboDL.exe`。
2. `Ctrl+N`，粘贴链接。**第二行起填同一文件的镜像地址，会自动多源加速。**
3. 选保存目录、连接数，点「开始下载」。
4. 完成后右键任务 →「打开文件」或「打开所在文件夹」。

快捷键：`Ctrl+N` 新建 · `Ctrl+V` 粘贴添加 · `Delete` 移除 · 双击打开文件。

## 全部免费

没有免费版 / Pro 之分，也没有内购与激活码。

| 能力 | 支持 |
|---|---|
| 同时下载任务 | 最多 16 个，多的自动排队 |
| 每任务连接数 | 最多 64 |
| 多源聚合加速 | ✓ |
| 整机精确限速 | ✓ |
| 手动指定 SHA256 / MD5 | ✓ |
| HTTP / SOCKS5 代理 | ✓ |
| 断点续传 / 自动校验服务器摘要 | ✓ |
| 批量粘贴、按类型归档 | ✓ |

个人与商业用途都可以，不弹广告、不限速、不收集数据、不用注册。

## 关于按钮

工具栏右侧的「关于」里能看版本号、机器码，以及项目主页与两份法务文档的链接。

> 代码里保留了离线授权模块（`downloader/license.py`）。当前 `FREE_MODE = True`，
> 所有功能对所有人开放；改成 `False` 才会按 Pro 授权码分版本，届时
> `tools/make_license.py` 签发的码才生效。

## 命令行

```powershell
tdl "https://example.com/big.iso" -o D:\dl -n 16
tdl "https://a.com/x.iso" -m "https://b.com/x.iso" --limit 20   # 多源 + 限速 20 Mbps
tdl --speedtest                                                  # 测链路天花板
tdl --help
```

参数：`-m/--mirror` 镜像 · `-o/--out` 目录 · `-n` 连接数 · `-b` 块大小 ·
`-f` 另存名 · `--no-resume` · `--limit` Mbps · `--verify sha256:…` · `--proxy`。

## 数据与隐私

不收集任何数据，无统计 SDK、无崩溃上报、无设备指纹。本地仅保存：

- `data/config.json` 设置 · `data/tasks.json` 任务列表 · `data/license.json` 授权状态
- `<文件名>.tdl.json` 进度（完成后自动删除）
- 注册表 `HKCU\Software\TurboDL` 仅一个首次运行时间

删除 `data` 文件夹即清空。若程序目录不可写（例如装在 Program Files），自动改用 `%APPDATA%\TurboDL`。

## 常见问题

**为什么跑不满带宽？** 先用「测速」功能分开判断：测速也慢 → 链路问题；测速快但下载慢 → 源站限速。
单源服务器给单 IP 的配额常常比你的带宽小得多，这时多源聚合才有意义。

**下载中断了怎么办？** 任务留在列表里，点「继续」即可，从块级断点接着跑（每 1.5 秒落盘一次）。

**校验失败？** 说明服务端文件已变或传输损坏，进度文件会被作废，需要重新下载。

## 从源码运行 / 开发

```powershell
python main.py                # 图形界面
python main.py --cli <链接>   # 命令行
```

目录：

```
main.py              入口（无参开界面，带链接走 CLI）
downloader/
  engine.py          下载引擎（块队列、多源、限速、校验）
  net.py             传输层（HTTP/S、代理、探测、连接复用）
  gui.py             桌面界面
  cli.py             命令行
  license.py         授权（离线 RSA 验签、试用、机器码）
  store.py           配置与任务持久化
  speedtest.py       链路测速
tools/
  keygen.py          生成发卡用 RSA 密钥对（只跑一次）
  make_license.py    签发 Pro 授权码
  screenshot.ps1     抓界面截图（官网用）
site/                官网与法务页（可直接放 GitHub Pages）
legal/               EULA / 隐私政策纯文本（随安装包分发）
build.ps1            出 exe + zip + SHA256 + 更新源
publish.ps1          发布到 GitHub（仓库 + Pages + Release）
```

发卡流程：

```powershell
python tools/keygen.py                                  # 一次性，生成私钥
python tools/make_license.py --buyer 张三 --days 365     # 限期
python tools/make_license.py --buyer 李四 --lifetime     # 永久
python tools/make_license.py --buyer 王五 --days 365 --machine A1B2-C3D4
python tools/make_license.py --check "TDL1.xxx.yyy"      # 验码
```

签好的授权码写在 `licenses/<订单号>.txt`。**当前 FREE_MODE 下不发卡也能用全部功能**，
这一套只是留着备用。
**`tools/private_key.json` 绝不能进仓库或发给客户**（已在 `.gitignore` 里）。

## 发布

```powershell
.\build.ps1                                   # 生成 release\
.\publish.ps1 -Repo "yourname/TurboDL"        # 建站 + 发 Release
```

之后在仓库 Settings → Pages 里把 Source 设为 `main` / `docs`（只需设置一次）。
