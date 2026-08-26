# Test Report vs. Test Execution

**Project:** Mustang ACNU Platform — QA Process Enhancements
**Raised in:** Test Strategy Plan Review (20 Aug), QA Process Enhancements (21 Aug), QA Process Enhancements Continuation (24 Aug)
**Registry reference:** P2 — *Add Test Report issue type (includes sign-off and transition)*
**Status:** For pre-alignment with Quality

---

## 1. The question

The team already runs Test Executions in Xray every day, and Xray already shows pass/fail counts
per execution and per test plan. So the fair question from the floor is:

> *"We already execute tests and the results are in Jira. Why do we need a separate Test Report
> issue type? Isn't that duplicated information?"*

The short answer: **a Test Execution is a record of work performed. A Test Report is a controlled
statement of what that work proves.** They are different artifacts with different owners, different
lifetimes, and — critically for a GxP system — different evidentiary weight. One is the raw material;
the other is the deliverable.

---

## 2. Side-by-side

| | **Test Execution** (Xray, exists today) | **Test Report** (proposed issue type) |
|---|---|---|
| **Answers** | "Did these test cases pass when we ran them?" | "Is the tested scope acceptable to release, on what basis, and who says so?" |
| **Scope** | One run of a set of tests, in one environment, at one moment | One release / milestone / test phase — spanning many plans and executions |
| **Granularity** | Per test case result | Aggregated: coverage, pass rate, deviations, open defects, residual risk |
| **Volume** | High — ~19–20 executions under a single test plan today | Low — one per release scope, by design |
| **Lifetime** | Operational; superseded by the next run | Permanent; frozen at approval |
| **Numbers** | Live — change on every rerun, retest, or reopened defect | Point-in-time snapshot, quoted and immutable once signed |
| **Workflow** | None meaningful — created, executed, done | Draft → In Review → Approved / Rejected, with gated transitions |
| **Approval** | No approver, no sign-off, no reviewer of record | Named QA Lead and Quality signature required |
| **Audience** | Testers, developers | Quality, Release Management, Programme leadership, auditors |
| **Narrative** | None. Only results and evidence | Deviation summary, workarounds, known issues, exit-criteria assessment |

---

## 3. What a Test Execution structurally cannot do

These are not preferences — they are gaps that no amount of Xray configuration on the existing
issue types closes.

**3.1 It carries no approval semantics.**
A Test Execution has no reviewer, no approver, and no state that means "Quality accepted this."
The registry item P1 — *add approval gates to the regulated workflow* — has nowhere to attach for
test outcomes. Today a release decision rests on a screenshot of a dashboard, not on an approved
record. A Test Report issue type gives the sign-off an object to live on, with role-gated
transitions so a tester cannot self-approve their own results.

**3.2 Its numbers are not frozen.**
Rerun a failed test tomorrow and yesterday's execution view tells a different story. That is correct
behaviour for an operational artifact and fatal for an evidentiary one. A release decision must be
reproducible: *these* were the results, at *this* commit, on *this* date. Only a snapshot record
that is versioned and closed can carry that.

**3.3 Its scope is a plan, not a release.**
Xray's hierarchy is Test Plan → Test Execution → Test. There is no container above the plan that
maps to "Agnew 0.1" or "M4". Regression, functional, performance (K6) and UAT results for one
release live in separate plans and cannot be rolled up into a single approvable statement. This is
also why the P1 *Releases* item is a prerequisite: without release versions, a report has no
boundary to report on.

**3.4 It has no home for the deviation narrative.**
The 20 Aug action item — *each release report must include a resolved deviation summary and a table
of all open defects with component, key, summary, planned remediation date and workaround* — has
literally no field to live in on a Test Execution. Known issues shipped knowingly, and the
justification for shipping them, are the part of testing that Quality and any inspector will read
first. Pass/fail counts are the part they will read last.

**3.5 It is not addressable as a controlled record.**
Executions are numerous, unversioned and disposable. You cannot cite one in a validation package,
attach it to a change request, or hand it to an auditor as *the* testing evidence for a release.

---

## 4. Why this matters more here than on a typical project

- **GxP validation evidence.** An approved test summary report is a standard expectation of
  computerised system validation. Raw execution data is an input to that report, not a substitute
  for it. We are currently producing the input and skipping the deliverable.
- **Opella QMS alignment.** Much of the current process is inherited from the Sanofi transition,
  with misleading labels and no release-level testing record. Agnew 0.1 is the first formal release
  intended to follow Opella process end to end — the report is the artifact that process expects.
- **Retailer certification.** Certification means a defined round of testing passed in both
  directions. That claim needs a signed record per certification cycle, not a link to a test plan
  that is still accumulating executions.
- **Leadership reporting.** The dashboard work for Paul and Pavon needs a stable, scoped object to
  aggregate. Rolling a KPI up from ad-hoc executions reproduces exactly the data-quality problems
  already documented in the registry (unpopulated fields, 20% of tests cancelled without a reason,
  defects linked to plans rather than cases).

---

## 5. What the Test Report issue type should carry

**Minimum fields**
- Release / version under test (depends on P1 Releases)
- Test phase or milestone (functional, regression, performance, UAT, certification)
- Scope statement: what was in scope, what was explicitly out
- Environment(s) and build under test
- Linked Test Plans and Test Executions (the audit trail back to raw results)
- Coverage summary: requirements in scope vs. requirements with executed tests
- Results summary: executed / passed / failed / blocked / cancelled, with cancellation reasons
- Resolved deviation summary
- Open defect table: component, key, summary, severity, priority, planned remediation, workaround
- Exit criteria assessment and residual risk statement
- Author, reviewer, approver, approval date

**Workflow**
`Draft → In Review → Approved` with `Rejected → Draft` as the return loop. Transition to *Approved*
restricted to QA Lead and Quality roles. No global "any → Cancelled" transition — the same
constraint already requested for the bug workflow (registry P1).

**Cardinality**
One report per release scope per phase. Not one per execution — that would be the duplication the
team is rightly wary of.

---

## 6. Objections raised, and the answers

**"This duplicates data that is already in the executions."**
It aggregates it, and adds what is not there: approval, scope boundary, deviation narrative and a
frozen point in time. The report links back to the executions rather than restating per-test results.
The same distinction we drew between *failure disposition* (what was observed) and *root cause
analysis* (why it happened) applies here: overlapping subject matter, different purpose, different
reader.

**"Can't we just use a Confluence page?"**
A Confluence page has no workflow states, no role-gated transitions, no queryable status, and no
structured link to the Jira/Xray objects it summarises. It cannot be reported on, and it cannot be
enforced as a release gate. It is fine as an attachment; it is not fine as the record.

**"Can't we reuse the Test Plan for this?"**
The Test Plan is a live container that keeps accumulating executions — it never closes, so it can
never be a snapshot. It also has no approval workflow, and its *Priority* field already means
something different from *Priority* on a defect (registry P3-07). Overloading it makes both
artifacts less clear.

**"We already have 2,500+ tests and 5,400+ records — is this a retrofit effort?"**
No. The Test Report is forward-looking and starts at the next release scope. There is no
requirement to construct reports for historical milestones. This is the same posture agreed for the
new mandatory fields: applied to new work, not backfilled across closed records.

---

## 7. Dependencies and sequencing

The registry sequencing already places this correctly:

1. **P1 — Releases.** Without release versions there is no scope for a report to bound. This is the
   hard prerequisite.
2. **P2 — Test Report issue type.** Gives the measurement somewhere controlled to live.
3. **Defect → test case linkage** (24 Aug discussion). A report's open-defect table is only as good
   as the linkage beneath it. Defects linked to test plans rather than failed test cases will
   produce a report that cannot be traced back to what actually failed.
4. **Mandatory resolution on closure** (P1). Without it, the resolved deviation summary cannot be
   generated — 131 of 218 done defects currently carry no resolution.

Everything else in the registry is easier to justify once release-scoped reporting works.

---

## 8. The ask to Quality

1. Approve the creation of a **Test Report** issue type in the Mustang Jira project, with the fields
   and workflow in section 5.
2. Confirm who signs: QA Lead as reviewer, Quality as approver — and whether a second Opella
   signature is required for GxP-classified releases.
3. Confirm the report is a **release gate** for Agnew 0.1 — i.e. no formal release without an
   approved Test Report for the scope.
4. Confirm placement in the QMS: which SOP or work instruction the report template hangs from,
   given the Sanofi-inherited documents still under revision.
