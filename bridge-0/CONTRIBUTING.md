# Contribute to Bridge-0 · 参与 Bridge 开发

**[First tasks · 新手任务](https://github.com/Yelan22CAT/model1/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22%20Bridge-0%20in%3Atitle)** · [Report a problem · 反馈问题](https://github.com/Yelan22CAT/model1/issues/new?template=bridge-0.md) · [Read the example · 阅读示例](README.md)

You can contribute in English or Chinese. We welcome clearer wording, new examples, tests and small fixes to the [parser](prototype/parser_v0_2.py), [renderer](prototype/renderer_v0_2.py) and [validator](prototype/validator_v0_2.py).

中英文均可。欢迎改善文档、补充示例和测试，或修复解析器、渲染器和校验器中的具体问题。

## No code needed · 不写代码也能参与

- **Spot an ambiguity?** In [#23](https://github.com/Yelan22CAT/model1/issues/23), quote the line and give two ways to read it. For example, does `valid` mean the record is well formed or the action was approved?
- **发现歧义？** 在 [#23](https://github.com/Yelan22CAT/model1/issues/23) 贴出那一行，写下两种理解。比如，`valid` 表示记录合格，还是操作已经获批？
- **Found a bug?** [Open an issue](https://github.com/Yelan22CAT/model1/issues/new?template=bridge-0.md) with a short, fictional input, what you expected and what happened. A proposed wording or translation is welcome too.
- **发现问题？** [新建 Issue](https://github.com/Yelan22CAT/model1/issues/new?template=bridge-0.md)，附上最短的虚构示例、预期结果和实际结果。也可以直接建议怎么改写或翻译。

## Run the example · 跑通示例

[Download the ZIP · 下载源码](https://github.com/Yelan22CAT/model1/archive/refs/heads/main.zip) · [Fork · 创建副本](https://github.com/Yelan22CAT/model1/fork)

Unzip the download or clone your fork. Run these commands in the folder containing `bridge-0/`. The v0.2 prototype uses only the Python 3.10+ standard library.

解压下载的源码，或克隆自己的 Fork。在包含 `bridge-0/` 的目录里运行以下命令。v0.2 原型只需要 Python 3.10 或更高版本的标准库。

```sh
python3 bridge-0/prototype/bridge_check_v0_2.py < bridge-0/demo_v0.2.bridge
python3 -m unittest discover -s bridge-0/prototype
```

Expect `"valid": true`, `C2` still marked `unknown`, and `OK` from the tests. The checker inspects the record. A release still needs full validation and human approval.

示例应输出 `"valid": true`，其中 `C2` 仍是 `unknown`，测试最后显示 `OK`。检查器只检查记录，发布仍需全面验证和人工批准。

## Send a change · 提交改动

1. Pick a [first task](https://github.com/Yelan22CAT/model1/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22%20Bridge-0%20in%3Atitle) or bring a small fix. Start a branch in your fork. For a new symbol or a change in meaning, discuss an example in an issue first.

   选一个[新手任务](https://github.com/Yelan22CAT/model1/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22%20Bridge-0%20in%3Atitle)，或提出自己的小修复。在自己的 Fork 里新建分支。要加符号或改变语义，请先在 Issue 里举例讨论。

2. Keep the change in `bridge-0/`. For a bug fix, add a regression test alongside the [existing tests](prototype/test_validator_v0_2.py). Run the commands above.

   改动限于 `bridge-0/`。修复程序错误时，参照[已有测试](prototype/test_validator_v0_2.py)补一条回归测试，再运行上面的命令。

3. Push the branch and open a pull request to `Yelan22CAT/model1` → `main`. Describe what changed, give a small example and list the checks you ran. Link the issue if there is one.

   把分支推到自己的 Fork，向 `Yelan22CAT/model1` 的 `main` 发起 PR。写清改动、示例和测试结果，有对应的 Issue 就附上链接。

## Scope · 范围

Use synthetic examples only. Leave out private data, credentials, changes to the Model 1 core and code that executes or approves actions. The maintainer decides what to merge.

只用虚构示例。请勿提交隐私数据、凭据、Model 1 核心改动，或能执行操作、代替人审批的代码。合并由维护者决定。

[Bridge-0 license · 许可](LICENSE) · [Repository guidelines · 仓库总指南](../CONTRIBUTING.md)
