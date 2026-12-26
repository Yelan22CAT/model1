# 65 — Engineering Language, Feedback, and Dual Review

**Status:** Public-safe adaptation of a method Full-Push; effectiveness has not been independently compared.

For a code change, first resolve decision-critical terms and acceptance conditions with the project owner. Choose a feedback signal that can show the user-visible failure or desired behavior. Review the result on two axes: **standards** (maintainability, safety and project conventions) and **specification** (the actual requested behavior and authorized scope). Passing one axis does not imply passing the other. Bind the claim of completion to a commit, relevant checks, expected and observed results, remaining risks, and rollback conditions.

Written instructions are guidance until an actual test, type check, policy gate, CI run, or responsible reviewer enforces them. Self-authored tests that mirror an implementation do not supply independent acceptance. Use proportionate checks for the task; neither mandatory test-first work nor multiple agents follows from this method.

**Attribution:** Inspired by [Matt Pocock's skills collection](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194), which is MIT licensed. The original skills and vocabulary remain the author's. This public page summarizes a project adaptation and copies no skill file. The project-specific private installation is a separate repository action; this page makes no claim that it changed model weights or guarantees code quality.
