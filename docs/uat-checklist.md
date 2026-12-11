# User Acceptance Testing (UAT) Checklist

Use this checklist to plan, execute, and sign off UAT for a change. Link each test case back to a requirement ID in the tracker (for example, BR-001).

## 1. Entry criteria
- [ ] Approved BRD / requirements baseline is available
- [ ] Test environment is ready and matches production configuration
- [ ] Test data is prepared (including edge cases and negative cases)
- [ ] UAT testers and business approver are named
- [ ] Known defects from system testing are documented

## 2. Test cases
| ID | Requirement | Scenario | Expected result | Actual result | Pass / Fail | Tester | Date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UAT-001 | BR-001 | Happy path |  |  |  |  |  |
| UAT-002 | BR-001 | Validation / error handling |  |  |  |  |  |
| UAT-003 | BR-002 | Permissions / access control |  |  |  |  |  |

## 3. Execution checks
- [ ] End-to-end business process works as designed
- [ ] Reports, notifications, and audit trail are correct
- [ ] Performance is acceptable with realistic data volumes
- [ ] Accessibility and usability checks completed
- [ ] Regression of affected existing processes completed

## 4. Defects
| Defect ID | Severity | Description | Requirement | Status | Retest result |
| --- | --- | --- | --- | --- | --- |
|  | Critical / Major / Minor |  |  | Open / Fixed / Deferred |  |

## 5. Exit criteria
- [ ] All Must-have requirements pass UAT
- [ ] No open Critical or Major defects (or formally accepted with workaround)
- [ ] Training, support, and go-live communications are ready
- [ ] Rollback / contingency plan is agreed

## 6. Sign-off
| Name | Role | Decision | Date |
| --- | --- | --- | --- |
|  | Business approver | Go / Go with conditions / No-go |  |
