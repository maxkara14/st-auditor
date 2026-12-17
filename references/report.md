# Reporting contract

Prioritize evidence. Use the user's language. Give the target, revision, date and scope. No issue quota. State when evidence is insufficient.

## Severity and confidence

| Severity | Impact |
|---|---|
| 🔴 CRITICAL | Data loss or corruption, total failure, severe confidentiality or host impact |
| 🟠 HIGH | Broken core flow, major state divergence or recurring serious failure |
| 🟡 MEDIUM | Scenario-specific defect or noticeable performance, compatibility or UX problem |
| 🔵 LOW | Minor inconvenience or localized quality issue |
| ⚪ IMPROVEMENT | Optional enhancement or optimization |

Independently choose tested, confirmed by code, probable or needs verification. Label hypothetical consequences. A passing test in a mock environment supports only that environment.

## Finding template

### [ID] Specific title

- Severity, category and confidence
- File and line range, affected functions
- Description and technical root cause
- Reproduction steps or necessary conditions
- Consequences and concrete evidence from code or a real test
- Recommended solution and a minimal example only if useful
- Regression risk and how to verify the fix
- Complexity (low, medium or high)

## Full report

1. **Overall assessment.** Summarize strengths and weaknesses. Give a table of justified scores out of ten for functionality, stability, performance, architecture, code quality, ST compatibility, security, data integrity, UX, mobile, extensibility and release readiness. Use insufficient evidence where needed.
2. **Architecture and operation.** File responsibilities, lifecycle and data flow.
3. **Issue summary.** Table with ID, severity, title, file, confidence and complexity.
4. **Detailed findings.** Use the template above in descending severity.
5. **Performance.** Workload mechanisms, measurements, limitations and optimizations.
6. **UI and visuals.** Concrete improvements consistent with existing style.
7. **Technical debt.** What needs work, what to preserve and why.
8. **Development ideas.** Include all stage 13 fields for each idea.
9. **Quick wins.** High benefit for low effort.
10. **Remediation plan.** P0 before next release, P1 high priority, P2 planned, P3 optional. Include dependencies and order.
11. **Regression checklist.** Give actions and expected results for every manual case. Distinguish planned cases from completed tests.
12. **Coverage.** Files, scenarios, commands, actual results, ST versions and sources, static analysis, hypotheses, omissions and constraints.
13. **Verdict.** Is the extension ready? Identify must-fix issues, highest-value changes, strengths, deferrable work, what to avoid rewriting and the first three improvements if justified.
