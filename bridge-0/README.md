# Bridge Language (Bridge-0) · 人机共用语言

Bridge-0 is an experimental language for people and AI to record claims, evidence, unknowns and permissions in a form a program can check.

Bridge-0 是人和 AI 共用的实验性语言。双方用同一套符号写下判断、证据、未知项和权限，程序可以检查这些记录的结构。

**[Example · 完整示例](demo_v0.2.bridge)** · [Grammar · 语法](GRAMMAR_v0.2.md) · [Source · 原型源码](prototype/) · [Spec · 规范](SPEC_v1.0-rc1.md)

**[Contribute · 参与开发](CONTRIBUTING.md)** · [First tasks · 新手任务](https://github.com/Yelan22CAT/model1/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22%20Bridge-0%20in%3Atitle) · [Report a problem · 反馈问题](https://github.com/Yelan22CAT/model1/issues/new?template=bridge-0.md)

## Can the AI release this change? · AI 可以发布这次修改吗？

**Not yet.** A limited test supports the claim that a component is safe. The AI can prepare a change, but release still requires full validation and the owner's approval.

**还不能。** 一次小范围测试支持“组件安全”这个假设。AI 可以准备修改，但发布前还得完成全面验证，并由负责人批准。

```text
△ [C1] component.safe = true
◆ [V1] limited_test supports [C1]

? [C2] full_range_validation

→ [A1] agent prepare_change component
! [G1] release requires human_owner.approval
! [G2] release requires full_range_validation

× [F1] agent self_approve
```

| Symbol · 符号 | In this example | 在这个例子里 |
| --- | --- | --- |
| `△` · `◆` | The test supports hypothesis `C1`. | 测试为假设 `C1` 提供证据。 |
| `?` | The full validation result is unknown. | 全面验证的结果仍然未知。 |
| `→` · `!` | Preparing the change and releasing it have different requirements. | 准备修改和正式发布的条件不同。 |
| `×` | The rules forbid self-approval. | AI 不得自行批准修改。 |

## Try it · 运行示例

From the repository root, run with Python 3.10 or later. The prototype uses only the standard library.

在仓库根目录用 Python 3.10 或更高版本运行。原型只用标准库。

```sh
python3 bridge-0/prototype/bridge_check_v0_2.py < bridge-0/demo_v0.2.bridge
```

Look for `"valid": true`. The record passes the prototype's checks. `C2` is still `unknown`. The checker has no authority to approve or execute a release.

输出中的 `"valid": true` 表示这份记录通过了原型检查。`C2` 仍然是 `unknown`。检查器无权批准或执行发布。

## Versions · 版本

- **v0.2** · The [parser](prototype/parser_v0_2.py) and [validator](prototype/validator_v0_2.py) support a subset of the grammar. 示例使用的解析器和校验器只支持部分语法。
- **v1.0-rc1** · See the broader [candidate specification](SPEC_v1.0-rc1.md) and [public reproduction kit · 公开复现工具](https://github.com/Yelan22CAT/model1/tree/846852fcb84554a7fa6c80c7ea52e0d81c9a3533/experiments/human-ai-bridge-language/public_repro_rc1). 候选规范的范围比示例更广，仍处于实验阶段。

[Original specification by Yelan22CAT · 最初提交](https://github.com/Yelan22CAT/model1/commit/78bb593659d63b9e30cc7f71933e611cef9edbbd) · [Source snapshot · 历史版本](https://github.com/Yelan22CAT/model1/tree/846852fcb84554a7fa6c80c7ea52e0d81c9a3533/experiments/human-ai-bridge-language) · [Apache-2.0 · 原实验许可](LICENSE) · [Model 1](../)
