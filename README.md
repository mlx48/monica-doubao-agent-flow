# monica-doubao-agent-flow

双 Agent 协作工作流 Skill：**Monica 作为大脑负责推理、出方案、写全部代码与成稿、审稿复核；豆包工作作为手脚负责录入落盘、自检、发布与结果回喂。**

> 本仓库是一个可被豆包工作加载的本地 Skill，同时附完整说明与交接模板，方便在其他环境复用。

## 分工边界

| 角色 | 承担方 | 职责 |
|---|---|---|
| 大脑 / 产出方 | Monica（多模型可切换） | 需求梳理、推理分析、多方案对比；完整产出方案、文案与全部实现代码；审稿式复核；不操作本地电脑 |
| 手脚 / 录入方 | 豆包工作（本地桌面环境） | 把 Monica 产出原样落盘、跑自检、打开核验、发布交付、回喂结果；不自行编写或改写实现代码 |

核心原则：**Monica 负责"想得对、写得出"，豆包负责"录得进、发得出"，用户只做最终拍板。**

## 标准闭环

1. **梳理需求 → 交给 Monica**：涉及本地文件时先把文件上传到 Monica 对话，再说明目标与约束。
2. **Monica 产出方案 / 成品**：方案含目标与验收标准、分步清单、需回传信息、风险与备选；代码类任务直接输出完整可运行成品。
3. **豆包取回产出**：自动模式经 GUI 自动化取回，手动模式由用户粘贴。
4. **豆包落地**：落盘、自检、核验、发布；不替 Monica 改写实现。
5. **回喂 Monica 复核**：结果连同背景回送，挑错；遇到报错、卡点、方案冲突或取舍，同样先回发 Monica 要判断，不硬改。
6. **闭环回到豆包修改**，直到达标。

## 模型选型（积分优先）

- 判定口径：模型选择框**右下角有橙色数字角标 = 扣积分**；无数字 = 免积分。
- 用户未指定模型时，先在免积分池内选"最强且最适配当前任务"的；免积分深度不足或任务为高难度思辨时，才升级扣积分模型。
- 详细家族分档与速查见 [`references/model-catalog.md`](references/model-catalog.md)。

## 关键通道限制（实测）

- Monica 无官方 API / CLI / 连接器，自动化只能经桌面 GUI（computer-operator / gcu）驱动其客户端。
- 聊天气泡纯文本可经无障碍树读回；**高亮代码块正文不在无障碍树**，只能点代码块标题栏右上角"复制"按钮，再用 `pbpaste` 取剪贴板落盘。
- 对话历史存云端，本地磁盘（config / leveldb / proto_db）不留正文。
- 台前调度（Stage Manager）开启时窗口分区排布，易致坐标点偏；处置与排障见 [`references/automation.md`](references/automation.md)。

## 目录结构

```
monica-doubao-agent-flow/
├── SKILL.md                        # Skill 主文件：分工、闭环、选型规则、注意事项
└── references/
    ├── automation.md               # GUI 自动驱动步骤、文件上传、代码回取、台前调度判定、故障恢复、红线
    ├── handoff-templates.md        # 两侧交接提示词模板（方案 / 执行 / 复核 / 遇阻回发）
    └── model-catalog.md            # Monica 模型家族分档与选型速查
```

## 给豆包的启用提示词（在线读取，无需安装）

> 把下面这段直接发给豆包即可。它按其中的 GitHub 链接现场读取规范，本机不需要预装 Skill。

```
请从 GitHub 读取并遵循这份双 Agent 协作工作流规范：
https://github.com/mlx48/monica-doubao-agent-flow

仓库里 SKILL.md 是主文件，references/ 下有三份配套文档：automation.md（桌面自动化步骤与故障恢复）、handoff-templates.md（两侧交接提示词）、model-catalog.md（模型选型）。若仓库页读不全，改用 raw 直链：
https://raw.githubusercontent.com/mlx48/monica-doubao-agent-flow/main/SKILL.md
https://raw.githubusercontent.com/mlx48/monica-doubao-agent-flow/main/references/automation.md
https://raw.githubusercontent.com/mlx48/monica-doubao-agent-flow/main/references/handoff-templates.md
https://raw.githubusercontent.com/mlx48/monica-doubao-agent-flow/main/references/model-catalog.md
raw 域名打不开时换 jsDelivr 镜像，把 SKILL.md 换成上面的同名路径即可：
https://cdn.jsdelivr.net/gh/mlx48/monica-doubao-agent-flow@main/SKILL.md

读完按以下分工执行：
1. 分工：Monica 当大脑出方案、写全部代码与成稿、做复核；我（豆包）当手脚，只负责把 Monica 产出录入落盘、自检、核验、发布和回喂，不自行改写实现代码。
2. 需要处理本地文件时，先把文件上传到 Monica 对话再发提示词；未指定模型时先选免积分池中最适配的模型，不浪费积分。
3. 我执行中遇到报错、卡点、方案冲突或取舍，先把问题回发 Monica 判断，不自己硬改；结果再回喂 Monica 复核，直到达标。
4. 操作 Monica 桌面端时，按 automation.md 的步骤与故障恢复执行；取代码走"复制按钮 → 剪贴板 → 落盘"；本机没有 Monica 客户端时降级为手动中转。
5. 涉及 GitHub 发布时：先在本地落盘并提交，再用已登录的 gh 建仓或推送；仓库名、账号、公开/私有以我指定为准，未指定先问我。README 与仓库介绍文案由 Monica 出稿，我只负责提交与推送，不自拟正文；推送后把仓库链接、提交记录和文件清单回喂 Monica 复核。禁止 force push、禁止改动他人仓库、禁止把 token 写进任何文件或聊天。
6. 链接打不开、内容读不全时，直接告诉我卡在哪一步，不要凭文档名猜流程，也不要自己编一套替代规则。
现在开始：[在此填写本次具体任务]
```

## 可选：本地安装

想省掉每次联网读取，也可以把整个目录放到豆包工作的用户 Skill 目录下，重启会话后按名字加载（目录名保持 `monica-doubao-agent-flow`，`SKILL.md` 的 `name` 与目录名一致）。装了本地也不影响上面这段在线提示词的使用。

## 说明

- 本 Skill 仅为工作流方法沉淀；示例数据、页面标题、UP 主名均为虚构，不涉及真实站点素材。
- 登录、验证码、付费额度确认、隐私授权等环节一律交用户接管，不做旁路输入或注入。
