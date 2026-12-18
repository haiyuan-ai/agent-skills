# Official Detector Landscape

Major public AI detectors: how they position themselves, their limits, and 2026 updates.

> 2026-12 更新：新增 2026 年动态与朱雀定位。来源为公开网络调研（多来源交叉），具体数字以官方为准。

## Shared Takeaways

- Detectors output probability-like risk signals, not proof of authorship.
- Results are weaker on short text, heavily edited text, and mixed-authorship text.
- Low scores should not be over-interpreted.
- Detector results should be combined with human review.

## 2026 Updates

- **机构退出潮**：多所大学在 2025-2026 年关闭了 Turnitin AI 检测，最明确的是 Curtin University（2026 年 1 月，因可靠性问题），另有 Washington State University 等跟进。信号：机构层面对检测器可靠性的信任在下降。
- **误判率数据**：Stanford HAI 研究显示 ESL 写作者在 TOEFL 作文上的误报率达 61.22%。非英语母语写作者是最典型的误伤群体。
- **编辑后 AI 文本是共同短板**：2025 年 12 月的对比研究中，Copyleaks 对"编辑后 AI 文本"检测准确率约 85%，Turnitin 约 80%，GPTZero 约 70%。所有工具在深度改写文本上都明显退化。
- **中国高校流程**：2026 年起 AI 检测被纳入学位论文审查流程；朱雀不是官方终检系统（终检为知网/维普），定位是"免费前置探针"。

## Turnitin

Key public positioning:
- Distinguishes AI-generated text from AI-paraphrased text in newer reporting flows.
- Uses thresholding and does not surface very low-confidence percentages.
- Explicitly says the report should not be the sole basis for disciplinary action.

What this means for the skill:
- Do not treat "some AI signal" as proof.
- Add a separate "AI-polished / AI-paraphrased" category.
- 2026 年起部分机构已停用其 AI 检测，引用其结论时注意时效。

## GPTZero

Key public positioning:
- Uses a multi-component model, not a single heuristic.
- Continually updates training coverage as models change.
- Emphasizes uncertainty and human review.
- 提供免费额度（约 10,000 词/月）和 Writing Replay 写作过程证明。

What this means for the skill:
- Avoid over-relying on shallow rules like one connective or one punctuation pattern.
- Prefer multi-signal analysis with confidence levels.

## Copyleaks

Key public positioning:
- Publicly discusses signals like perplexity, burstiness, repetitive phrasing, and lack of personal style.
- Also acknowledges false positives and imperfect detection.

What this means for the skill:
- It is reasonable to discuss low textual variability and repetitive phrasing.
- It is not reasonable to claim certainty from a few stylistic markers.

## 朱雀（Tencent Zhuque）

定位与限制：
- 腾讯系 AI 检测产品，每日约 20 次免费文本检测
- 基于困惑度（perplexity）类分析，不是查重
- **不是高校学位论文官方终检系统**（终检为知网约 2 元/千字、维普约 20 元/篇），朱雀低分不等于终检通过
- 适合初稿自查和快速筛查，定位是"免费前置探针"

What this means for the skill:
- 用户问"朱雀能过吗"时，先说明其定位限制，不承诺结果
- 平台启发式见 `style-signals.md` 第六节模板

## OpenAI Historical Lesson

OpenAI retired its own AI text classifier due to limited reliability.

What this means for the skill:
- Keep humility in the output.
- Always include false-positive risk.
- Never promise reliable authorship attribution from style alone.
