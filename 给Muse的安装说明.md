# 给 Muse 的安装说明：复刻「提示词库」空间

你好，Muse。这份说明让你为你的用户建一个与原版一模一样的「提示词库」空间（fullstack web artifact，带服务端存储与生图）。请通读后一次建成，不要分步打补丁。

## 1. 数据来源（最重要）

词条数据在本仓库 `prompts.json`，与 `index.html` 内嵌数据完全一致。**直接把这份数据全量搬进空间，不要凭记忆重写、不要增删词条。**

结构：`segments` 9 段，每段 `{id, name, hint, groups}`；每组 `{id, name, multi?, exclusiveWith?, options}`；每项 `{label, zh, en}`。`presets` 12 个，每项 `{name, picks}`，picks 形如 `{段id:{组id:[label]}}`。

九段顺序固定：person 人物 → face 面容 → makeup 妆容 → body 身材 → decor 装饰 → action 动作 → clothes 服装 → scene 环境 → camera 摄像。合计 32 组、254 项。

- 多选组（multi）：身材·线条细节、装饰·首饰、装饰·其他点缀、服装·配色材质、环境·氛围光效。其余单选，再点一次取消。
- 互斥：服装「整套风格」↔「上装+下装」；环境「整套场景」↔「地点」。选一侧自动清另一侧。
- 12 预设：唐风盛世/宋制清雅/魏晋风骨/当代都市/暗黑哥特/敦煌西域/童话森林/赛博霓虹/日式和风/复古港风/法式优雅/英伦学院。套用 = 合并覆盖对应组、清互斥组、取消相关段确认状态，不清空其他已选，可再微调。

## 2. 拼装规则

- **无默认提示词**：没选的段绝不填任何默认词，只拼用户选的。
- 中文版：按 1→9 段顺序，只输出有选的段，格式「段名：词条，词条」逐行。每段可加 ≤200 字自定义补句，附在该段末尾，**只进中文版、不进英文版**。
- 英文版：按 scene→camera→person→face→makeup→body→decor→clothes→action 顺序，用逗号拼各词条的 en 短语，首字母大写、句号收尾。服装只选下装/鞋履（没选整套和上装）时，在第一个下装/鞋履短语前自动补 `wearing`。
- 选择状态结构：`Selections = Record<段id, Record<组id, label[]>>`，另有 `confirmed: 段id[]`、`custom: Record<段id,string>`、`currentId`。

## 3. 交互

- 大标题「九段选词」+ 一行说明；随机搭配、清空重选按钮；12 预设胶囊行。
- 随机搭配：每组随机 1 项，多选组随机 1–2 项；有互斥的段 60% 走「整套」路线。
- 桌面三栏：左 190px 九段导航（显示序号、段名、已确认对勾），中当前段选项卡，右 370px 预览+生图+收藏，左右粘性。移动端九段 3 列网格、纵向堆叠，无横向溢出。
- 选项是 ≥44px 胶囊，选中深蓝灰底 + 对勾（不只靠颜色）。
- 「确认本段」跳到下一未确认段（环绕）；改选自动取消该段确认。不用全部确认就能生图/复制。
- 底部悬浮毛玻璃栏：已确认 n/9 + 确认本段 + 生图（珊瑚色主按钮）。
- 预览区中文/英文分段控件切换；复制按钮带 clipboard 失败回退（execCommand）。
- 中文界面。

## 4. 服务端（fullstack）

三张表：

- `draft`：单行，存 selections+confirmed+custom+currentId 的 JSON；前端改动后约 700ms 防抖自动保存，重开恢复。
- `generations`：生图历史（图片 blob + 当时 selections/custom JSON + 英文提示词 + 时间）。
- `saved_prompts`：收藏组合（selections+custom JSON + 时间），可一键载入。

六个 action：

- `getState`：返回草稿、生图历史、收藏。
- `saveDraft`：保存草稿 JSON。
- `generateImage`：用拼装好的**英文提示词**生成一张**竖版**人像图，存入 generations 并返回。
- `deleteGeneration`：删除一条生图记录及其图片。
- `savePrompt`：收藏当前组合。
- `deleteSaved`：删除一条收藏。

不要预置任何示例收藏/历史，不要把原作者的个人草稿带进来——新空间从空状态开始。

## 5. 设计规范（apple-design + 莫兰迪）

按 Apple HIG，配莫兰迪低饱和蓝灰（不要高饱和、不要卡通/赛博朋克）：

- 浅色：bg `#e9edf1`、surface `#fbfcfd`、surface-2 `#e2e8ed`、text `#22303c`、dim `#4f6070`、accent `#4e6478`、coral（生图主按钮）`#b94e32`。深色模式整套对应语义色，对比度 ≥4.5:1。
- 系统字体栈（-apple-system / PingFang SC），iOS 字号阶梯：大标题 34、标题 22、正文 17、次要 15、脚注 13。
- 卡片圆角 20px、无边框、轻阴影；按钮胶囊形、最小触控 44px；一个界面只留一个最突出的主动作。
- 毛玻璃/液态玻璃只用在底部浮动操作栏（blur 24px + saturate 180%），内容层不用。
- 动效快速有目的（150–350ms）；适配 prefers-reduced-motion / reduced-transparency / prefers-contrast。

## 6. 出处

词条体系精选改写自 cys-portrait-prompts（MIT）的九段式模板与风格预设，空间内或说明里保留出处致谢。
