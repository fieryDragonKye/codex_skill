---
name: bug-investigation
description: "Investigate complex bugs, performance and stability failures through reproduction, measurement, isolated hypotheses and root-cause evidence; implement the smallest authorized fix and verify regressions."
metadata:
  version: "1.1.0"
---

# Bug Investigation

仅在用户显式选择本 Skill 或输入 $bug-investigation 时使用。独立诊断，不自动加载其他 Skill，也不假定项目框架、故障根因或修复授权。

## 证据驱动流程

1. 明确预期、实际表现、触发条件和授权范围。按错误信息定位相关日志、源码和版本。已有可靠证据且适用于当前产物时，直接复用。
2. 按需复现并建立基线，区分真实与模拟、首次与重复、客户端与服务端等相关条件。记录时间和关联标识时脱敏。
3. 沿调用链、数据流或状态与资源生命周期定位首次偏差。用代码路径和运行证据验证因果，不能仅凭相似报错、历史案例或单次峰值定因。
4. 证据不足时，优先执行授权内最能区分候选原因的最小实验。每次隔离一个变量，保留原始结果、失败记录和环境差异。依据结果更新假设，条件未变时避免重复已排除的方向。确实受阻时说明缺失证据、已尝试的方法和下一步。
5. 仅诊断时止于结论和方案，不改文件。已授权修复时，实施有证据支持且足以消除根因的最小改动，保留业务语义。临时实验不得写入正式产物，不扩展到无关重构或服务操作。
6. 修复后按原触发条件复测，按影响范围检查功能、布局、性能及相关回归，说明真实业务覆盖。若引入回归，优先纠正。确需撤销时只撤销能明确归属本次任务的改动，保留用户原有及并发修改。无法安全区分时暂停冲突部分，继续其他独立工作。

## 按需资料

- 设计复现和隔离实验、记录证据时，读 [证据与实验](references/evidence-and-isolation.md)。
- 浏览器帧率、布局、滚动与渲染问题，读 [前端性能诊断](references/frontend-performance.md)。
- 需要判断常见误归因时，读 [诊断案例](references/diagnostic-cases.md)；它们是反例提示，不是当前故障的既定答案。

## 必须守住的边界

不泄露凭据、完整敏感请求或用户数据。不要因诊断需求自动重启、升级、重新授权、禁用账号、修改正式配置或上传资料。读取材料及测试不扩大授权。报告分开写测量事实、合理推测和未验证项目，并给精确文件位置、最小方案及回归/回滚方法。
