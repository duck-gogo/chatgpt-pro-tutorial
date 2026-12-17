# Pro 已开通，但模型入口或可用额度不符合预期怎么办？

> 更新于 2026 年 12 月 17 日

遇到这种情况，我会先暂停新的购买，把订阅、登录、模型入口和用量分开检查。付款成功只能证明这一步的结果，不能单独证明目标账号、档位、模型开放和额度都符合预期。

## 先按看到的现象选路线

| 现象 | 先检查什么 | 暂时不要做什么 |
|---|---|---|
| 有付款记录，但目标套餐没出现 | 原订单结果、购买目标与当前登录账号 | 再买一笔相同商品 |
| 当前或历史 Pro 订单已付款但未生效 | 是否回原订单核对目标账号并主动确认提交 | 用新商品替换未决原订单 |
| 历史 20× 订单显示续订安排完成，到期时间却没变 | 本次是否为到期自动扣费安排、扣费是否已完成 | 当成立即覆盖失败再下一单 |
| 历史 20× 订单扣款失败、不可用或已变 Free | 原渠道账单、通知邮件与订阅是否终止 | 假定曾开通过就一定能重新购买 |
| 已显示 Pro，但 Codex 用量或功能像另一个账号 | 登录方式、账号和工作区 | 公开上传登录文件或凭据 |
| 订阅正常，但找不到 Astra 等模型 | 客户端、模型选择器与实际开放范围 | 仅凭模型名称再买一次订阅 |
| Pro 有效，但提示限额或用量不足 | 限额对应的窗口、重置时间与功能 | 假定续费或覆盖能保证全部重置 |
| 有额度，但回答不符合预期 | 任务材料、范围、设置与验收要求 | 把结果质量问题直接当成套餐错误 |

## 第一步：确认订阅本身

打开当前账号的订阅管理页，对照自己的购买记录，确认账号、目标档位、有效期或下次扣款时间。注意不同页面可能只显示“Pro”，不一定直接写出 Pro 100 / 200 / 500；信息不足时继续核对，不要仅凭一个标签判断档位。

如果付款或订单还没有明确结果，回到原购买渠道查询。超过其说明时间仍无变化时，通过对应支持入口处理，不重复下单。已有订阅换档的人，也要复查 [付款前确认的账期与覆盖条件](../articles/pro-upgrade-renewal-checklist.md)。

在 PlusGO 付款后，先用下单手机号找到原订单，看是否已核对邮箱并提交。Pro 500 的开通进度看原订单。历史 20× 续订订单如约定到期扣费，安排完成时不会立刻延长有效期。见[额度变化与历史订单](../articles/pro-20x-pause-and-renewal.md)。

若已变 Free，**退出前先在 Settings → Account 确认购买账号邮箱与登录方式**，收据邮箱可能不同。Apple 隐藏邮箱账号用原 Apple 账号的“继续使用 Apple”。确认后再退出重登；App 内购按 App 的 Restore purchases 同步。仍异常由原渠道核实账单，不重复买。[官方登录排查](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · [历史订单验收](../articles/pro-20x-pause-and-renewal.md#renewal-status)。

## 第二步：确认正在使用哪一种登录方式

我会在客户端的账号菜单中确认当前账号和工作区，再与购买目标比较。若使用 Codex，尤其要区分：

- **ChatGPT 账号登录**：使用订阅对应的访问路径，仍受账号和工作区条件约束。
- **API 凭据登录**：属于单独的按量计费路径，不使用个人 Pro 的包含用量。

两种方式的可用功能也可能不同。给 ChatGPT 账号购买 Pro，不会让另一套 API 账单自动变成订阅账单。[登录方式与计费边界](https://learn.chatgpt.com/docs/auth)

确认登录错误时，在自己的设备上使用正常退出、登录流程。不要上传认证文件、完整 Session、Cookie 或访问凭据来求助，也不要把凭据交给陌生人代查。

<a id="第三步检查模型入口而不是只看发布消息"></a>

## 第三步：检查模型与速度选项

在实际使用的客户端查看模型与推理设置。ChatGPT 桌面端和 Work 的模型控件位于输入框附近；Codex CLI 可用 `/model` 查看可选项。先确认客户端版本与设置，再核对自己账号实际出现的选项。[模型选择与可用性](https://learn.chatgpt.com/docs/models)

需要注意：

- 查看模型名称和所处界面。同一款模型在 ChatGPT 与 Codex 里可能用不同的名字。
- 可用性受开放进度、登录方式和客户端影响；不同界面不一定同时出现同一个选项。
- 在公司管理的工作区中使用时，先确认当前工作区和相应权限，必要时联系管理员。
- 更新客户端可以排除部分界面或兼容问题，但不会自动授予账号没有的访问权限。
- Codex CLI 用 ChatGPT 登录时，GPT-6.3 Astra 要求版本 0.177.1 或以上，GPT-6.2 Astra 和 GPT-6.2 Sol 要求 0.166.0 或以上。桌面端可通过 `Menu → Check for Updates` 更新后重启。
- 不要通过手填隐藏名称或照抄他人的配置，把“可以填写模型名”理解为“已获得使用权”。

**在 Pro 200 里找不到 Ultrafast？** ChatGPT 里打开 Older models，选择 GPT-6.2 Sol Work，默认的 GPT-6.2 Sol 没有这个选项。在 Codex 里选择 GPT-6.2 Sol，再查看闪电图标。GPT-6.3 Astra 只有 Fast 加速选项。见[速度设置](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)和[客户端要求](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)。输入预测另看[适用范围](../README.md#composer-predictions)。

## 第四步：查看具体限额与重置时间

打开 [Usage](https://chatgpt.com/codex/settings/usage)，记录页面显示的限额名称、已用或剩余口径、重置时间。Codex CLI 也可用 `/status` 查看。不要把会员到期日和用量重置时间当成同一个时间点。[用量查询](https://learn.chatgpt.com/docs/pricing#where-can-i-see-my-current-usage-limits)

Pro 在 ChatGPT 和 Codex 中共用周额度。如果本周在 ChatGPT 做了大量文件分析，Codex 可用量也可能减少。若只在某个功能或模型上看到限制，先记下具体提示。购买点数不能解锁套餐不支持的速度选项。[用量边界](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)

如果刚覆盖或换档，不要据此假定额度必然全满；回看本次购买条件与账号显示。页面数据似乎有误、重置后仍不符合预期时，保留时间与脱敏提示，联系对应支持方核对。

频繁用完但没有异常提示，可以用 [一周用量记录](../articles/pro-usage-journal.md) 判断持续需求。只偶尔缺少用量时，再比较 [等待重置、点数与 Reset](https://github.com/duck-gogo/chatgpt-plus-tutorial/blob/main/articles/codex-credits-recharge-guide.md)，不要把它们当成同一种权益。

## 求助时准备哪些材料

向确认过的支持渠道说明：发生时间与时区、客户端及版本、实际提示、当前套餐、是否刚换档，以及已做过哪些检查。订单问题仅在原购买渠道的私密沟通中提供必要的订单信息。

公开提问只保留问题描述和脱敏内容，去掉邮箱、手机号、订单号、支付信息、公司文件和会话凭据。文档中的失效链接或错误表述可以走 [纠错入口](../CONTRIBUTING.md)；那里不是账号或订单售后入口。

如果订阅、模型和用量都正常，只有结果质量不满意，可以继续看 [回答质量异常排查](https://github.com/duck-gogo/chatgpt-plus-tutorial/blob/main/troubleshooting/chatgpt-answer-quality.md)。

[返回开通验收](../README.md#steps) · [专题目录](../articles/README.md) · [资料索引](../SOURCES.md)
