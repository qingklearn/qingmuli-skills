# 模板工厂 Agent API

逐页融合已上线。Agent 根入口为 `https://book.qingmuli.com/api/admin/template-factory`。本手册面向独立 Agent Key。真实模型准备状态随部署配置变化，且首次真实生产需要另行授权。

## 连接与范围

发送 `Authorization: Bearer <运行时注入的 Agent Key>`。JSON 请求设置 `Content-Type: application/json`。把凭据绑定到唯一 HTTPS 目标，禁用跨主机凭据转发，日志隐藏请求头。员工继续使用原后台身份。Agent Key 禁止与管理员请求头混用。无有效凭据通常返回 401，越权返回 403，跨项目或不存在的对象返回 404。只访问通过此 Key 对应 Agent 建立且仍归其所有的项目。

下文使用 `F = /api/admin/template-factory`、`P = F/projects/{project_id}`、`W = P/page-ws`。页面号从 1 开始。

| 请求 | 输入与输出 |
| --- | --- |
| `GET F/mode` | 返回 `chat,planning` 的 `ready,model_id`。图像能力从页面工作区查看。 |
| `GET F/options` | 查作品类型、画幅、纸张、语言、主体和锁定字段。数量按作品类型校验。 |
| `POST F/projects` | `{"requirement":"商品需求简述","mode":"chat","spec":{...}}`，201 返回 `id` 和项目详情，创建本身零模型费。 |
| `GET F/projects` · `GET P` | 查自有项目和当前详情。规划后 `plan.generic_plan` 给出摘要和页面方案；`items[].has_baby` 是逐页融合决策；`readiness` 用于检查冲突。 |
| `PUT P/spec` | `{"spec":{...}}`，局部合并。常用字段有 `work_type,title,brief,style_hint,delivery_mode,page_count,item_count,includes_cover,needs_text,aspect,width_mm,height_mm,language,subject_type,reserve_subject,locked,dynamic`。显式宽高以毫米为单位；页数与数量同时提交时保持一致。 |
| `GET P/chat` · `POST P/chat` | GET 读历史及当前 `spec`。POST `{"message":"需求、限制或反馈","task_id":"唯一标识"}` 触发真实创意交流，返回本轮回复和最新项目。 |
| `POST P/confirm-requirement` | `{"task_id":"唯一标识"}` 触发真实整本规划。先排除 `readiness.conflicts`。成功后状态为 `planned`。 |
| `POST P/revise` | `{"instruction":"明确的方案调整","task_id":"唯一标识"}`，真实规划调用。生产锁或已有生成记录可能阻止整套改版。 |
| `POST P/confirm` | 无请求体，校验待确认方案并锁定生产快照，状态为 `confirmed`。属于制作步骤。 |
| `GET W` | 读取 `busy,job_status,outline_only,can_generate_real,image_models`。逐页融合决策在 `draft.has_baby`。每页含 `draft,draft_revision,status,review_status,active_version,versions,effect_versions`。 |
| `PUT W/{n}/draft` | `{"revision":1,"draft":{"scene":"调整后的场景"}}`，按当前草稿修订号合并并保存，零模型费用。`draft.has_baby` 是布尔值，true 表示融合客户素材，false 表示直接绘制完整画面。旧文本或草稿缺字段时沿用旧项目口径。Agent 确认整本后不能改变该字段；员工接手后可调整。更改融合选择后需重新核对本页提示词、区域与选用图片。 |
| `POST W/{n}/chat` | 缺提示词时传 `{"revision":1,"task_id":"唯一标识","mode":"real","confirm":true,"prepare_prompt":true}`。仅适用于已确认且提示词未齐的提纲页。已齐的页面可直接走生成。意图为改稿时用 `prepare_prompt:false` 并提供 `message`。 |
| `GET P/test-materials` | 返回已登记的合成测试人物 `items[].material_kind,material_id`。清单为空时联系员工请运维登记。 |
| `POST W/{n}/generate` | 场景图和效果图共用入口。需当前 `revision`、唯一 `task_id`、`confirm:true`、明确模式和模型。效果图请求见下一节。 |
| `POST W/{n}/compose` · `POST W/{n}/select-version` | 对已有选用底图进行程序排版或选用成功的历史场景版本。排版用 `{"revision":2,"draft":{}}`，选用用 `{"version_no":2}`。效果图属于预览，不能被选作底图。 |
| `GET P/book-ws/asset?page=1&version=2&kind=art` | 下载自有成功版本。场景图和效果图均按实际版本号取 `art`，有 `has_composed` 时可取 `composed`。默认 PNG，`preview=320` 或 `960` 返回 WebP。 |
| `GET P/costs/detail` | 返回项目账目、项目预算及 `agent_budget`。其中包含 `project_limit_cny,agent_limit_cny,agent_held_cny,tasks`。任务有 `task_id,scope,status,held_cny`。 |

首次研发使用 `spec.style_hint` 和对话表达风格。可匿名读取公开目录做参考，访问公开目录时不发送 Agent Key。当前 Agent 路径无需且不接受 `style_source_id` 或请求体内的 `real_authorization`。附素材、读客户照片、全局费用、调预算、正式审核、提交模板库、发布和删除等操作由员工处理。

## 独立效果图请求

调用 `POST W/{n}/generate` 时，后端读取确认快照的视觉媒介、配色、光线、材质和一致性规则，与本页提示词组合。冲突时整套风格优先。草稿仍只保存单页内容。与当前方案绑定且可用的参考风格在提交时附加。GPT Image 档可带去重后的参考图，主体图和指定的场景底图优先占用参考图名额。此行为也适用于省略 `scene_version` 的直接效果图，无需传额外风格字段。

单页聊天沿用确认风格。员工在逐页工作区可通过聊天开启或关闭当前页融合，切换时同步更新本页设计。开启融合时需要配套动作或摆位、构图、主体区域和融合提示词，关闭时清除融合专用配置。其他页、整套方案和已有图片版本继续保留。Agent 确认整本后仍受逐页融合决策锁约束。

真实生产获准后，从工作区选择支持参考图且 `ready:true` 的 GPT Image 档，从测试素材列表选择已登记人物。下面的 ID 和版本仅为示例。

```json
{
  "revision": 2,
  "task_id": "<唯一任务标识>",
  "mode": "real",
  "confirm": true,
  "image_model": "gpt-image-2",
  "image_resolution": "2k",
  "effect": {
    "material_kind": "factory_test_person",
    "material_id": 123
  }
}
```

只对 `has_baby:true` 的选中页使用测试素材生成效果预览。其他页不传 `effect`，直接生成完整画面。已有的姓名、年龄变量继续由订单排版替换。固定日期按原文保留，本版本没有新增自动替换日期的变量。

不带 `scene_version` 时，工厂直接依据本页设计和合成测试人物生成完整画面；适用于首轮四张样张。后续明确需要基于已出底图时，可传自有项目当前选用的成功场景版本。效果图在 `effect_versions`，使用其 `version_no` 下载，`is_mock` 为 true 的只能用于流程验证。图片只在凭据允许的情况下读取，用视觉能力检查真实图片内容。生成是同步请求，可用另一连接读取 W 中的 `busy` 和版本状态。

## 预算、状态与交接

- 项目额度、Agent 累计额度、既有工厂范围限制和模型闸门共同生效。预留和系统记账用于后端执行，不构成供应商实际账单上限。读 `costs/detail` 并核对 `image_models` 的可用档与估算。调用方记录耗时，以及已记账金额、未知占用和日后核实的供应商实际金额。
- 每个付费意图使用全局唯一 `task_id`。401 核对密钥，402 停止并核对预算，403 核对权限和模型闸门，404 核对归属和版本，409 重新读取状态或修订号，422 修正请求，502/503 或断线后先查状态与费用。原请求未确认终态前暂停。只有在确认旧任务已结束且重做获批时，才用新标识发起新任务。
- `reserved` 可能在途或中断，`unknown` 是待核对占用；重复任务不自动扣第二次。工作人员处理待核对任务。首次研发只保存项目和四张效果图。员工从现有后台查看，首次发起制作写操作时接手，接手后 Agent 对该项目的访问返回 404。
