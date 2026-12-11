# 手绘风工作台（handraw-client）

本仓库整合了**手绘风生图工作台桌面客户端**源码及配套素材图库，方便本地运行、二次开发与小红书图文/公众号配图工作流使用。

## 目录结构

- **[handraw-client/](handraw-client/)**：手绘风生图工作台完整源码（Go + Wails v3 + 内嵌 Web 前端 + Chrome/Edge 多平台发布助手扩展）。
  - 上游仓库：[yang0/handraw-client](https://github.com/yang0/handraw-client)（同步自提交 `a21c191`）
  - 开源协议：Apache License 2.0（保留原作者 `yang0`、`手绘风 Handraw` 及原仓库署名，详见 [handraw-client/LICENSE](handraw-client/LICENSE) 与 [handraw-client/NOTICE](handraw-client/NOTICE)）
- **[hanfu-pose/](hanfu-pose/)**：《形与衣》汉服人物参考图库前端与索引数据。
  - 上游仓库：[ban-ge/hanfu-pose](https://github.com/ban-ge/hanfu-pose)（代码 MIT，原创图片 CC BY 4.0，大型图片目录 `hanfu-pose/assets/` 保留在本地、未推入远端）

---

## 快速开始：如何运行手绘风工作台

### 方式一：直接下载预编译桌面端（免安装 Go，推荐最快上手）

从官方镜像下载单文件绿色版，双击即可运行（Windows 10/11 内置 WebView2）：

- **官网下载页**：https://handraw-style.com/?view=download
- **Gitee Releases（国内推荐）**：https://gitee.com/yang02010/handraw-client/releases
- **GitHub Releases**：https://github.com/yang0/handraw-client/releases

> Windows 首次运行如遇 SmartScreen 提示，点击「更多信息 → 仍要运行」即可。

### 方式二：从本仓库源码运行 / 编译（需 Go 1.26+）

在 [handraw-client/](handraw-client/) 目录执行（前端 `web/` 为原生嵌入资源，**无需**执行 `npm install` 或前端构建）：

```powershell
cd handraw-client

# 1) 直接以桌面窗口模式启动
go run ./cmd/handraw

# 2) 或以 Web 模式启动（默认监听 http://127.0.0.1:18520 并自动打开浏览器）
go run ./cmd/handraw web

# 3) 编译 Windows 无黑框桌面端 exe
go build -ldflags "-H windowsgui" -o dist/handraw.exe ./cmd/handraw
```

> 客户端首次启动会自动释放内置手绘风格/版式/配色资源包；也可通过环境变量 `HANDRAW_PACK_DIR` 指定本地 [yang0/handraw-style](https://github.com/yang0/handraw-style) 仓库目录。

---

## 小红书图文 5 步创作与草稿箱同步流程

1. **配置出图通道**：打开客户端后，可在「设置」中选择登录 `handraw-style.com` 官网通道，或配置自己的 OpenAI 兼容 API Key（BYOK，密钥仅存本机）。
2. **进入「生图 → 小红书套图」**：底部切换到 `📕 小红书套图`（自动按小红书 3:4 竖图排布），输入主题（如「冬季暖胃美食」），选择页数（默认 4 页，可选 6/8/9 页），种草文可点左下角 `+` 上传单张清晰商品图，点击 **生成大纲**。
3. **微调分镜并批量跑图**：AI 会自动拆分封面、干货内页与总结收藏卡并锁定统一画风与配色；可点击卡片右上角展开单页大编辑窗口微调标题/要点/图型，确认后点击 **批量生成全部**；单页不满意可单独点 **重绘**，也可 **导出 ZIP**。
4. **生成配套文案**：点击 **生成小红书文案**，自动生成主标题、备选标题、正文及话题标签，支持「换一批」与「手机预览」，微调口语化表达后点 **发小红书草稿箱**。
5. **安装「发布助手」一键同步草稿箱**：
   - 在客户端进入 **设置 → 浏览器插件 → 手绘风多平台发布助手**，点击「准备并打开插件目录」（源码位于 [handraw-client/extensions/handraw-publisher](handraw-client/extensions/handraw-publisher)）。
   - 在 Chrome / Edge 打开 `chrome://extensions`（或 `edge://extensions`），开启右上角 **开发者模式** → **加载已解压的扩展程序**，选择该文件夹即可自动配对本地 `127.0.0.1:18520`。
   - 浏览器中保持小红书创作服务平台登录态，在发布弹窗勾选「小红书图文」点同步，即可自动填好图片、标题、正文与标签并暂存至草稿箱（不直接群发）。
