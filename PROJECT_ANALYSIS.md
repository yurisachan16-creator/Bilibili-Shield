# Bilibili-Shield 项目分析报告

基于本地源码快照 `d:\社团练习\开源社区\Bilibili-Shield` 的静态分析整理。

## 1. 项目结构

### 1.1 目录树（核心）

```
Bilibili-Shield/
  Bilibili-Shield-V1.3.1.user.js        # 用户脚本主入口
  README.md                              # 使用说明/功能矩阵/更新日志
  LICENSE                                # MPL-2.0
  index.html                             # 静态展示页
  script.js                              # 展示页交互（Live2D/动效）
  styles.css                             # 展示页样式
  全能护盾库/违禁词/ban.json              # 词库样例（仓库内容，脚本运行时主要用远端）
  全能护盾库/违禁词/**/UP Video Ban.json  # UP/视频封禁样例（注意 JSON 格式问题）
  Live2d/33/*                            # 展示页 Live2D 模型资源
```

### 1.2 项目形态与组织方式

- 无构建系统/无包管理文件（未发现 `package.json`/`tsconfig`/`webpack` 等），属于“直接分发的用户脚本”形态。
- 核心逻辑几乎全部集中在单文件 `Bilibili-Shield-V1.3.1.user.js` 内，通过多个 class/对象实现模块化拆分。
- 展示页（index.html + script.js + styles.css + Live2D 资源）用于宣传与演示，不参与用户脚本运行。

### 1.3 技术栈与主要依赖

**核心运行环境**
- 浏览器 + Tampermonkey/Violentmonkey 用户脚本（`@run-at document-start`）。

**用户脚本外部依赖（@require）**
- Viewer.js：评论图片预览组件（脚本内用 `new Viewer(...)`）。
- SparkMD5：用于 WBI 签名的 `w_rid` 计算（`SparkMD5.hash(...)`）。

**用户脚本平台 API（@grant）**
- `GM_xmlhttpRequest`：跨域拉取云端词库 JSON。
- `GM_getValue`/`GM_setValue`：保存开关、缓存规则、保存更新时间等。
- `GM_registerMenuCommand`：注册“强制重置 UI”等菜单命令。
- `unsafeWindow`：hook `fetch/XMLHttpRequest` 与访问站点全局状态。

**外部服务**
- `api.bilibili.com`：评论接口、nav 接口、关系接口（拉黑）等。
- `arkn.icu`：云端屏蔽词库 JSON（脚本默认订阅源）。

**展示页依赖（与脚本功能无直接耦合）**
- PixiJS / Live2D cubism core / pixi-live2d-display、Google Fonts、Font Awesome。

## 2. 功能模块

### 2.1 模块清单与关系

| 模块 | 主要职责 | 输入 | 输出/副作用 | 依赖 |
|---|---|---|---|---|
| Logger | 日志收集、开发者模式输出、压制部分站点报错 | 日志事件 | `STATE.logs` 更新、控制台输出 | `CONFIG/STATE` |
| Toast | 页面 toast 提示 | 文本、类型 | DOM 注入/展示/消失 | DOM |
| RuleManager | 规则缓存/同步/解析/匹配 | 远端 JSON/缓存 | `CONFIG.rules`，`validate(text)` | `GM_*`、`GM_xmlhttpRequest` |
| CSSInjector | CSS 级隐藏/修复/解锁评论样式 | 开关配置 | `<style>` 注入 | `CONFIG.settings` |
| SmartCleaner | DOM 级广告占位符清除 | DOM 变化 | 隐藏节点 | `MutationObserver` |
| DanmakuCleaner | DOM 级弹幕清理 | 弹幕节点文本 | 隐藏/清空节点 | `RuleManager.validate` |
| NetworkInterceptor | 网络层拦截与数据清洗 | fetch/XHR 响应 JSON | 返回被清洗的 Response/responseText | `unsafeWindow`、`RuleManager.validate`、UserActionManager |
| UserActionManager | 自动拉黑（登录态） | mid、用户名 | 调用 B 站关系接口 | Cookie（bili_jct） |
| UnlockManager | 未登录画质解锁 + 评论区复原 | 页面 URL/站点全局状态/API | 注入评论 DOM、分页/排序交互、尝试请求清晰度 | `SparkMD5`、Viewer、`fetch` |
| UIManager | Shadow DOM 控制面板与开关绑定 | 用户点击/切换 | 更新 GM 值、触发重注入/同步 | `GM_*`、RuleManager、CSSInjector |

### 2.2 核心流程（概览）

```mermaid
flowchart TD
  main[main()] --> RM[RuleManager.init]
  main --> CSS[CSSInjector.init]
  main --> NI[NetworkInterceptor.init]
  main --> SC[SmartCleaner.init]
  main --> DC[DanmakuCleaner.init]
  main --> UM[UnlockManager.init]
  main --> UI[UIManager.init]

  RM -->|validate(text)| NI
  RM -->|validate(text)| DC
  UI -->|toggle settings| CSS
  UI -->|manual sync| RM
  NI -->|autoBlockUser| UAM[UserActionManager.blockUser]
```

### 2.3 核心功能“输入-处理-输出”

#### A. 云端词库同步与匹配

- 输入：云端 JSON（订阅源 URL）或缓存（GM 存储）。
- 处理：
  - 解析黑白名单；将本地预设词加入黑名单；在开启“屏蔽新闻资讯”时加入 newsKeywords。
  - 仅当条目形如 `/.../` 时按正则编译；否则按普通字符串处理。
  - validate(text) 采用“白名单优先”，命中白名单直接放行；否则命中黑名单则拦截。
- 输出：用于弹幕/评论/推荐流过滤的判定函数与规则集合。

#### B. 推荐流/评论 JSON 数据清洗（网络层）

- 输入：命中规则的接口响应 JSON（通过 hook fetch 或 XHR）。
- 处理：
  - 推荐流：剔除 `goto` 为 `ad/live/game_card` 的条目；对 `title` 做规则匹配；可选过滤默认头像用户。
  - 评论：递归过滤 `replies` 与楼中楼；对 `content.message` 做规则匹配；可选过滤默认头像用户；具备空值保护。
  - 可选触发“自动拉黑”：对命中规则的用户调用关系接口（仅登录态有效）。
- 输出：返回给页面的“已清洗 JSON”，并产生日志与可选的拉黑网络请求。

#### C. 弹幕拦截（DOM 层）

- 输入：弹幕层新增节点文本。
- 处理：对 node.textContent 调用 validate；不通过则隐藏并清空节点内容。
- 输出：用户可见弹幕减少，达到“实时净化”效果。

#### D. 未登录评论查看（WBI 签名 + DOM 复原）

- 输入：未登录访问视频/番剧/动态/专栏页面；需要 oid/type 等关键参数。
- 处理：
  - 生成或替换为标准评论容器结构，并注入配套 CSS。
  - 通过 nav 接口获取 wbi_img key，计算 mixinKey；对请求参数做签名得到 `w_rid`（带 5 分钟缓存）。
  - 调用 `x/v2/reply/wbi/main` 获取评论，渲染主楼与楼中楼；支持最热/最新切换、分页、图片预览。
- 输出：未登录也可浏览评论区（但依赖接口稳定性与页面结构适配）。

#### E. 未登录画质解锁（侵入式 hook）

- 输入：未登录访问视频页，且开启解锁选项。
- 处理：改写 localStorage.setItem、修改 Object.prototype getter、延长部分 setTimeout，并轮询播放器按钮触发 requestQuality。
- 输出：尝试在未登录下请求更高画质（强依赖站点实现细节，兼容性风险较高）。

## 3. 代码质量评估

### 3.1 规范性与可读性

优点
- 以 class 分模块，职责相对明确，便于从功能入口定位。
- 开关集中在 `CONFIG.settings` 且持久化，符合用户脚本“可控/可回滚”原则。
- 过滤逻辑对空值与异常有一定容错（尤其是评论过滤与 WBI 缓存）。

主要问题/风险
- 单文件承载过多职责（UI、网络、解锁、CSS），导致维护、审计与回归测试成本高。
- 高侵入性改写点较多：fetch/XHR、localStorage、Object.prototype、setTimeout，容易引发与站点升级/其他脚本冲突。
- 大段 CSS/HTML 以字符串内联，缺少结构化抽象（模块复用与调试困难）。

### 3.2 测试与持续集成

- 未发现测试框架与用例（无 `tests/`、无 `package.json` 等）。
- 未发现 CI 配置（无 `.github/workflows` 或其他 CI 配置）。

### 3.3 文档与可维护性

- README 覆盖：功能矩阵、安装、云端同步机制、支持页面、隐私与免责声明、更新日志。
- 仓库内同时存在“脚本运行依赖的远端词库”与“随仓库附带词库文件”，建议在文档中进一步明确二者关系与格式契约。

## 4. 使用场景与适用问题

典型使用场景
- 净化 B 站：隐藏广告/占位符、过滤推荐流、过滤垃圾评论与引战弹幕、拦截诱导登录弹窗。
- 访客增强：在未登录状态下加载评论区，获得接近原生的浏览体验。

适合解决的问题类型
- 前端内容治理：基于可更新的规则库做文本过滤。
- DOM 异常/广告占位符治理：MutationObserver + 结构特征识别。
- API 结果治理：在“页面消费数据前”清洗 JSON，降低 UI 层复杂度。

性能与扩展性（工程视角）
- 性能主要开销来自：MutationObserver + 轮询、以及对响应 JSON 的 parse/stringify。
- 规则匹配以 Set/contains 为主，规模上升时更建议控制 regex 数量与匹配策略；同时将过滤范围限定在命中 URL 以减少额外开销。
- 扩展新增页面/新接口过滤相对容易，但“侵入式 hook 的兼容风险”会随功能增长而放大。

## 5. 同类项目对比（高层）

与“全家桶增强脚本”（如 Bilibili-Evolved）相比
- 同类脚本通常覆盖：下载、播放器增强、更多页面 UI 自定义等；而本项目更聚焦“净化 + 访客解锁 + 规则同步 + 可视化控制面板”。
与“轻量去广告/净化脚本”相比
- 本项目优势：网络层清洗 + DOM 层清理双通道、云端词库同步、Shadow DOM 面板隔离、可选自动拉黑。
与“单功能解锁脚本”相比
- 本项目优势：评论解锁实现较完整（排序、分页、图片预览等），并与净化体系共用规则与 UI。

## 6. 规则格式契约与改进建议

### 6.1 当前规则解析规则（以 RuleManager 实现为准）

- 黑白名单来源：
  - JSON 数组：视为黑名单。
  - JSON 对象：
    - 黑名单键支持：`blacklist` / `ban` / `keywords`
    - 白名单键支持：`whitelist` / `white` / `allow`
- 条目类型：只接受非空字符串。
- 正则条目识别：仅当条目满足 `/.../` 形式才编译为 RegExp；否则全部按普通字符串处理（contains 匹配）。

### 6.2 发现的问题（以仓库内 ban.json 为例）

- `全能护盾库/违禁词/ban.json` 中存在大量“看起来像正则”的条目（包含 `^`、`.*`、`[]` 等），但未用 `/.../` 包裹。
  - 结果：这些条目会退化为“子串匹配”，实际命中率与预期正则语义可能不一致。
- `UP Video Ban.json` 含 `//` 行注释，不是严格 JSON；若未来纳入脚本自动解析，需要先统一格式。

### 6.3 建议（不破坏兼容的最小策略）

- 词库生产侧：将确需正则语义的条目统一改为 `/.../` 形式，并在 README 的“同步机制”章节补充一段格式约定。
- 解析侧（可选增强）：增加对“明显正则语法但未包裹”的兼容识别（需要谨慎，避免误把普通字符串当正则导致误伤）。

## 7. 最小侵入式性能与兼容性改造建议清单

以下建议按“尽量不改变现有用户行为/不引入构建系统”为原则：

1) 降低轮询频率与观察范围
- 将 UnlockManager 的 URL 轮询改为更稳妥的事件驱动（例如监听 pushState/replaceState 或 SPA 路由变更）；或至少降低轮询频率并加防抖。
- SmartCleaner/DanmakuCleaner 的 observer 监听范围尽量缩小到目标容器出现后再 observe，减少全局 subtree 观察。

2) 网络拦截更精确匹配
- 对 `isTarget(url)` 的 URL 命中规则更精细（例如限定 host/path），避免对非目标接口产生额外开销或误处理。

3) 规则匹配性能
- 对 `validate(text)` 中的“遍历 Set 做 includes”可做长度阈值与预过滤（例如过短文本不匹配某些词库段），或将高频关键词拆分为更低成本的匹配结构（但需评估复杂度与收益）。

4) 降低侵入式 hook 风险（画质解锁相关）
- 将 Object.prototype 与 setTimeout 的全局改写替换为更局部的 hook（只在确认播放器对象存在时操作、并在离开页面时撤销）。
- 为高风险开关增加“启用后提示”与“恢复默认”快捷项，降低用户误操作成本。

5) 可维护性
- 将 UI CSS、解锁评论 CSS 拆分为独立字符串常量/模板函数块（仍保留单文件发布），减少跨功能耦合。
