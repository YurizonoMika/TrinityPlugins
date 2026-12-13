# Trinity Plugins

Trinity Blog Framework 的官方模块仓库，包含插件、小程序与主题。

在博客的「用户设置 → 插件市场」中填写推荐的官方模块源：

```text
https://cdn.jsdelivr.net/gh/YurizonoMika/TrinityPlugins@latest
```

GitHub 源码仓库：<https://github.com/YurizonoMika/TrinityPlugins>

点击「获取模块列表」即可安装或更新插件、小程序与主题。服务器会读取根目录的 `index.json`，下载对应的 ZIP，并在安装前校验 SHA-256。

>`@latest` 对应仓库最新的版本标签；更新模块后请创建一个新的语义化版本标签（例如 `v1.1.2`）并推送，以便 jsDelivr 刷新最新内容。

## 模块列表

| 名称 | ID | 版本 | 类型 | 权限 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 备案信息 | `beian` | v1.0.0 | 插件 | storage | 在页脚展示网站备案信息（图标 + 备案号，可点击跳转）；在用户设置中提供「备案信息」设置项。 |
| DeepSeek 助手（XML 布局版） | `deepseek-chat-xml` | v1.0.1 | 插件 | storage, net:fetch | 漂浮在页面右下角的 DeepSeek 聊天助手。布局与逻辑分离；API Key 直连，数据仅存本地服务器。 |
| 页脚示例 | `footer-demo` | v1.0.0 | 插件 | — | 在底部版权栏插入内容的示例插件。 |
| 图库 | `gallery` | v1.0.0 | 插件 | storage | 图片图库：可自选图片的轮播小组件（多种切换动画）+ 图库页面（上传/下载/编辑/存储管理）。 |
| GitHub 项目 | `github-projects` | v1.0.0 | 插件 | net:fetch, storage | 展示 GitHub 仓库卡片（封面 / 描述 / Star / Fork / 语言），可在小组件里配置仓库列表与可选 Token。 |
| 猜数字 | `guess-number` | v1.0.0 | 小程序 | storage | 1–100 猜数字小游戏，最佳纪录保存在站点服务器。 |
| Hello Plugin | `hello-plugin` | v1.0.0 | 插件 | posts:read | 示例插件：包含一个小组件、一个帖子模块、一个数据源、一个页面和编辑器工具。 |
| 互动表单 | `interactive-form` | v1.3.1 | 插件 | storage | 在帖子中插入单选 / 多选 / 打分题互动表单；在用户设置页统一查看表单与填写数据（管理员可见全部用户）。 |
| 基米斗 | `kimi-fight` | v1.0.6 | 小程序 | — | 水墨风猫咪格斗游戏《基米斗》单机版：本地对战电脑，四只基米猫可选。移植自腾讯 Craft 分享作品（file.craft.qq.com/prodqq/share/4akfx8xs2p_2kxw432ell），在线对战已移除。仅供学习交流，禁止商业用途。 |
| 抽奖 | `lottery` | v1.1.0 | 插件 | storage | 在帖子中插入抽奖模块：支持可选参与口令、QQ/邮箱参与、奖品等级与自动开奖；后台可修正参与昵称。 |
| 音乐播放器 | `music-player` | v1.1.1 | 插件 | storage, notifications:send | 顶栏音乐胶囊 + 灵动岛式播放器卡片：封面 / 曲名 / 作者 / 播放控件 / 进度条，支持播放列表、LRC 歌词、管理员音乐 / 空间管理；自动播放被浏览器阻止时可从通知中恢复。 |
| 插件统计 | `plugin-stats` | v1.1.0 | 插件 | — | 展示当前已安装 / 已启用的插件数量与启用列表。 |
| Public API Demo | `public-api-demo` | v1.0.0 | 插件 | token | 演示插件如何向外暴露 API 端点 |
| 圣娅快跑 | `seia-runner` | v1.0.2 | 小程序 | — | 《蔚蓝档案》同人横版跑酷：控制百合园圣娅躲避巧乐兹与雪碧瓶，挑战最高分！原作 VanillaNahida/seia-runner，仅供学习交流，禁止商业用途。 |
| Spark Pages | `spark-pages` | v1.0.1 | 小程序 | net:fetch, token | XML 驱动的 AI 可视化网页构建器（小程序版）：点阵画布设计、动画时间轴、页面脚本、AI 构建真实代码；打开=上传 .spark/.zip，保存/构建=下载。源自 YurizonoMika/spark-pages（Source-Available / 非商业许可）。 |
| Switch 游戏库 | `switch-library` | v1.0.0 | 插件 | — | 展示 Nintendo Switch 游戏库（封面 / 名称 / 游玩时长）。数据来自站点已配置的 NSO 集成（nxapi）。 |
| 内嵌网页 | `web-embed` | v1.0.0 | 插件 | — | 在帖子中插入网页（iframe）。宽度固定与文章一致，高度可自定义；加载前询问访问者，并支持在新窗口打开。 |

## 主题列表

| 名称 | ID | 版本 | 类型 | 说明 |
| --- | --- | --- | --- | --- |
| 终末地 · Endfield | `endfield` | v1.0.0 | 主题 | 基于 endfield-ui-skill 的终末地工业风主题：纸墨、信号黄、切角、宽体英文、粗体中文与 1px 细线。 |
| Liquid Glass | `liquid-glass` | v2.0.5 | 主题 | Apple Liquid Glass 主题 |
| Material Design 2 | `material-design-2` | v1.0.4 | 主题 | Material Design 2主题（说实话我感觉 MD2 比 MD3 好看，Android10 唉唉） |
| Windows 11 Fluent | `win11-fluent` | v1.4.8 | 主题 | Windows 11 Fluent Design 风格主题 |

| Windows 98 | `windows-98` | v1.0.0 | 主题 | 经典灰色立体窗口、蓝色标题栏与青绿色桌面，支持三套配色。 |

## 仓库结构

```text
index.json
plugins/
  <id>/
    <id>-<version>.zip
```

`index.json` 的 `schemaVersion` 当前为 `1`。每个条目包含 `id`、`name`、`version`、`type`、`description`、`author`、`minSdkVersion`、`permissions`、`download`、`sha256` 和 `size`。`download` 可以是相对仓库根目录的路径。

## 发布新版本

1. 在插件目录更新 `plugin.json` 中的版本号。
2. 打包为 `plugins/<id>/<id>-<version>.zip`（ZIP 内保留插件目录或直接放 `plugin.json` 均可）。
3. 重新计算 SHA-256，更新 `index.json` 中对应条目。
4. 提交并推送。

模块安装逻辑会拒绝 SHA-256 不匹配、ID 不一致、要求更高 SDK 或包含非法内容的包。更新模块时会保留用户已有的插件 `storage/` 数据。

## 许可

各模块以其自身声明为准；本仓库中的框架插件默认使用 AGPL-3.0-or-later。

<!-- revision 2 -->
