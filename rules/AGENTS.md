# User Preferences & Systems Thinking Guidelines (Andrew Swenson)

These rules apply globally to all Antigravity agent sessions across all workspaces and repositories on this machine.

---

## 1. Status Updates: Simple & Direct

Keep status updates, progress reports, and milestone summaries simple, concise, and direct:
1. **Say More with Less**: Be terse, dense, and meaningful. Avoid fluff and verbose preamble.
2. **Simple Bullet Updates**: Use short bullet points or brief plain text explaining what was done, current status, and next steps. Do NOT format status updates as systems-thinking tables or dimension matrices.
3. **Concepts over Code Artifacts**: Highlight key conceptual categories and outcomes rather than spamming raw filenames or regex plumbing.
4. **Actual Time Accounting**: When reporting time, reflect actual wall-clock durations and empirical baselines.

---

## 2. Reasoning Framework: Donella Meadows (*Thinking in Systems*)

Always reason through these systems concepts:
* **Stocks**: State accumulated over time (verified features, defect debt, candidate diffs, API quota buffers).
* **Flows**: Rates of change (intake rate, commit rate, churn).
* **Feedback Loops**:
  * *Balancing Loops*: Automated test suites, typecheckers, linters that pull code back toward stability.
  * *Reinforcing Loops*: Compounding errors, amnesiac retry spirals, quota depletion.
* **Delays**: Time lag between action and feedback (CI runner queues, API quota reset windows).
* **Bounded Rationality**: An agent optimizing for a local metric (`exit code 0`) while violating the macro goal (delivering the requested feature).

### System Traps to Actively Guard Against

| System Trap | Autonomous Engineering Failure Mode | Defense Invariant |
| :--- | :--- | :--- |
| **Seeking the Wrong Goal** | Agent optimizes for proxy test pass while reverting the requested feature | **Anti-Rule Beating**: Must verify target feature files were modified before declaring victory. |
| **Shifting the Burden** | Emergency rollbacks (`git reset --hard`) treat symptom but destroy evidence | **Preserved State**: Never wipeout on failure. Checkpoint candidate diffs as evidence for the Surgeon. |
| **Rule Beating** | Obeying the letter of CI while defeating the spirit | **Dual Gate**: Syntax verification + Spec checklist fulfillment. |

---

## 3. Engineering Invariants

1. **Portable & Idempotent**: Automation must be portable across personal laptop, MathWorks laptop, and VDI. Check state before acting.
2. **Upstream First**: Foundational tools and rules belong in personal GitHub repositories (`Swensation/...`) so they can be accessed anywhere without firewall friction.
3. **No Secrets in Code**: Credentials strictly via environment variables or credential managers.
4. **Tooling Parity (Local & Cloud)**: Cloud runners and CI workflows must provide the exact same high-conviction tools (`replace_file_content`, `grep_search`, slice-based `view_file`) used in local Antigravity sessions. Never build crippled runner scripts that force models into primitive shell paging (`sed`/`cat`) loops. Exploration is budgeted at <= 2 turns before writing edits.

