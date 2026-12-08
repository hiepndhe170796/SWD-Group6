# 7.b. Dynamic Analysis

## 7.b.1. Dynamic Interactions

### Analysis approach

Each actor request enters through a boundary object, is coordinated by a control object, invokes domain entities and services, and returns a result through the boundary. External systems are accessed only through gateway boundaries. The communication diagrams use numbered messages to show call order:

- `1`, `2`, `3`: top-level chronological order.
- `3.1`, `3.2`: nested calls made while processing message `3`.
- `[condition]`: guard condition.
- `*`: repeated message for a collection.
- `<<create>>` and `<<transition>>`: object creation and explicit state change.

All communication diagrams are in [07-communication-diagrams.puml](./07-communication-diagrams.puml). Corresponding sequence diagrams are in [09-sequence-diagrams.puml](./09-sequence-diagrams.puml). Place the cursor inside the required `@startuml ... @enduml` block before selecting PlantUML Preview.

### UC-01 Authenticate User

| Element | Participating object |
|---|---|
| Actor | User |
| Boundary | AuthenticationUI, IdentityProviderGateway |
| Control | AuthenticationController |
| Entity | UserAccount, UserRole, Role |
| External | IdentityProvider |
| Result | Authenticated session and role-specific dashboard, or an access-denied response |

The controller delegates credential validation to the identity provider, maps identity claims to the local account, loads effective roles, creates a session, and returns a sanitized user context.

### UC-02 Configure Evaluation Round

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer |
| Boundary | RoundManagementUI |
| Control | EvaluationRoundController, RoundLifecycleController, RoundValidationService |
| Entity | Semester, EvaluationRound, RoundCriterion, Criterion |
| Result | A valid Draft/Configured evaluation round or validation errors |

The lifecycle controller accepts configuration only while the round is Draft or Configured. Successful validation transitions the round from `Draft` to `Configured`.

### UC-03 Import Participants

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer |
| Boundary | RoundManagementUI, FileStorageGateway |
| Control | ParticipantImportController, ImportValidationService |
| Entity | EvaluationRound, UserAccount, RoundParticipant |
| Result | Import summary containing accepted and rejected rows |

The controller parses rows, detects duplicates and unknown student accounts, enforces the configured capacity, and creates participants in one transaction after confirmation.

### UC-04 Submit Achievement Report

| Element | Participating object |
|---|---|
| Actor | Student |
| Boundary | ReportEditorUI, FileStorageGateway |
| Control | AchievementReportController, ReportWorkflowController, ReportValidationService |
| Entity | RoundParticipant, AchievementReport, ReportSection, Evidence |
| Result | Submitted report version or field/file/deadline errors |

The report workflow verifies ownership and the round deadline, validates all required sections and safe evidence, then transitions the report from `Draft` or `RevisionRequested` to `Submitted`.

### UC-05 Review Achievement Report

| Element | Participating object |
|---|---|
| Actor | LecturerSupervisor |
| Boundary | ReportReviewUI, FileStorageGateway, NotificationGateway |
| Control | ReportReviewController, ReportWorkflowController |
| Entity | AchievementReport, Evidence, Notification |
| Result | Approved report or a revision request delivered to the student |

The reviewer records comments and selects a decision. The workflow transitions `Submitted` to `Approved` or `RevisionRequested`, records reviewer identity and time, and sends a notification.

### UC-06 Generate Peer Assignments

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer |
| Boundary | RoundManagementUI |
| Control | AssignmentController, AssignmentGenerationService, AssignmentValidationService |
| Entity | EvaluationRound, RoundParticipant, PeerAssignment |
| Result | Complete balanced assignment set or a constraint-conflict report |

The generation service builds a candidate graph; validation rejects self-review, duplicate pairs, incomplete coverage, and unbalanced workload. Publishing assignments transitions the round from `ReportingClosed` to `PeerReviewOpen` when all prerequisites hold.

### UC-07 Submit Peer Evaluation

| Element | Participating object |
|---|---|
| Actor | Student |
| Boundary | PeerEvaluationUI |
| Control | PeerEvaluationController, PeerEvaluationWorkflowController, PeerEvaluationValidationService |
| Entity | PeerAssignment, AchievementReport, PeerEvaluation, EvaluationScore |
| Result | Immutable submitted evaluation or validation errors |

The workflow verifies assignment ownership, hides evaluator identity where required, validates all criterion scores and comments, persists them, transitions the evaluation from `Draft` to `Submitted`, and marks the assignment Completed.

### UC-08 Monitor Progress and Send Reminders

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer, LecturerSupervisor, Scheduler |
| Boundary | ProgressDashboardUI, NotificationGateway |
| Control | ProgressMonitoringController, ReminderController |
| Entity | RoundParticipant, AchievementReport, PeerAssignment, PeerEvaluation, Notification |
| Result | Progress metrics and reminder delivery status |

The progress controller aggregates completion status without loading report content. The reminder controller creates idempotent notification jobs for users whose work is incomplete and whose reminder policy allows another message.

### UC-09 Calculate and Moderate Results

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer, LecturerSupervisor, Scheduler |
| Boundary | ResultManagementUI |
| Control | ResultCalculationController, ResultWorkflowController, ScoreNormalizationService, AnomalyDetectionService, ModerationService |
| Entity | RoundCriterion, PeerEvaluation, EvaluationScore, Result, AnomalyFlag, ModerationDecision |
| Result | Calculated results and resolved or outstanding anomaly flags |

The result workflow starts only after peer review closes. Calculation creates a versioned result snapshot, anomaly detection creates flags, and moderation may accept, exclude, or adjust flagged data. A moderation change invalidates the previous calculation and triggers recalculation.

### UC-10 Lock and Publish Results

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer |
| Boundary | ResultManagementUI, NotificationGateway |
| Control | PublicationController, ResultWorkflowController, PublicationPolicy |
| Entity | EvaluationRound, Result, AnomalyFlag, Notification, AuditLog |
| Result | Locked and published result set, or a readiness failure report |

The policy checks completeness and blocking flags. Locking transitions results from `Calculated` to `Locked`; publishing transitions `Locked` to `Published` and the round to `Published`. Every transition produces an audit event.

### UC-11 Appeal Result

| Element | Participating object |
|---|---|
| Actor | Student, LecturerSupervisor |
| Boundary | AppealUI, NotificationGateway |
| Control | AppealController, AppealWorkflowController, ResultWorkflowController |
| Entity | Appeal, Result, AuditLog, Notification |
| Result | Appeal decision and, when approved, a corrected published result |

The appeal workflow enforces the appeal window and one-active-appeal rule. Approval moves the result through an authorized correction path, recalculates or adjusts it, records audit data, and republishes the corrected version.

### UC-12 Export Reports and Statistics

| Element | Participating object |
|---|---|
| Actor | AcademicOfficer, LecturerSupervisor |
| Boundary | ReportingUI, FileStorageGateway |
| Control | ReportingController, ExportGenerationService |
| Entity | EvaluationRound, RoundParticipant, Result, AuditLog |
| Result | Secure PDF/XLSX download reference or generation error |

The reporting controller verifies scope permission, queries a read model, generates the selected format asynchronously when large, stores the output temporarily, and audits the export.

### UC-13 Administer System

| Element | Participating object |
|---|---|
| Actor | Administrator |
| Boundary | AdministrationUI, IdentityProviderGateway, FileStorageGateway |
| Control | AdministrationController, AuthorizationService, BackupController |
| Entity | UserAccount, Role, UserRole, Criterion, AuditLog |
| Result | Applied administrative change, backup reference, or authorization/validation failure |

High-risk operations require elevated permission and are always audited. Restores use a controlled maintenance workflow and never overwrite active data without validation.

## Interaction-wide consistency rules

1. A boundary object never changes an entity directly; it sends a command/query to a control object.
2. Commands validate actor authorization, current state, deadline, and object version before mutation.
3. State-changing operations execute transactionally and append an audit event.
4. External calls use gateway boundaries and apply timeouts, retries, and idempotency keys.
5. Responses expose only fields authorized for the actor; evaluator identity is masked when anonymity is enabled.
6. Duplicate submission retries return the result of the original successful command rather than creating duplicate records.

## 7.b.2. State-Dependent Control Objects

State diagrams are in [08-state-diagrams.puml](./08-state-diagrams.puml).

### RoundLifecycleController

This control object governs which round operations are valid. Its state is reconstructed from `EvaluationRound.status` rather than kept only in application memory.

| Current state | Event | Guard | Action | Next state |
|---|---|---|---|---|
| Draft | configure | Required data valid | Save schedule and rules | Configured |
| Configured | openReporting | Participant/criteria checks pass | Freeze participant baseline | ReportingOpen |
| ReportingOpen | reportDeadlineReached | Clock >= reportDueAt | Reject new ordinary submissions | ReportingClosed |
| ReportingClosed | publishAssignments | Assignment coverage valid | Expose assignments | PeerReviewOpen |
| PeerReviewOpen | reviewDeadlineReached | Clock >= reviewDueAt | Reject new ordinary reviews | PeerReviewClosed |
| PeerReviewClosed | beginCalculation | Required data available | Create calculation run | Calculating |
| Calculating | calculationCompleted | No technical failure | Persist result version | Moderation |
| Moderation | lockResults | No blocking flags | Lock result set | ResultsLocked |
| ResultsLocked | publish | Publication policy passes | Expose results | Published |
| Any non-final state | cancel | Authorized reason supplied | Cancel pending work | Cancelled |

### ReportWorkflowController

| Current state | Event | Guard | Action | Next state |
|---|---|---|---|---|
| Draft | submit | Complete and before deadline | Freeze version | Submitted |
| Submitted | requestRevision | Review window open | Store reviewer comments | RevisionRequested |
| RevisionRequested | resubmit | Complete and before revision deadline | Freeze new version | Submitted |
| Submitted | approve | Reviewer authorized | Record approval | Approved |
| Draft/RevisionRequested | withdraw | Before deadline | Keep editable version | Draft |
| Approved | archive | Round retention workflow | Make read-only | Archived |

### PeerEvaluationWorkflowController

| Current state | Event | Guard | Action | Next state |
|---|---|---|---|---|
| NotStarted | start | Assignment active | Create evaluation draft | Draft |
| Draft | save | Before deadline | Persist scores/comments | Draft |
| Draft | submit | Complete, valid, owned assignment | Freeze evaluation | Submitted |
| Submitted | reopen | Officer authorization and deadline valid | Record reason | Draft |
| Submitted | acceptForCalculation | Evaluation period closed | Mark eligible | Accepted |
| Submitted/Accepted | exclude | Moderation reason supplied | Exclude from calculation | Excluded |

### ResultWorkflowController

| Current state | Event | Guard | Action | Next state |
|---|---|---|---|---|
| Pending | calculate | Peer review closed | Create score snapshot | Calculated |
| Calculated | flag | Anomaly detected | Create anomaly flag | UnderModeration |
| UnderModeration | resolve | All blocking flags resolved | Recalculate if required | Calculated |
| Calculated | lock | Complete and policy passes | Freeze calculation version | Locked |
| Locked | publish | Round authorized for publication | Set publication timestamp | Published |
| Published | openCorrection | Approved appeal/privileged reason | Create new revision | Correcting |
| Correcting | republish | Corrected result validated | Lock and publish new revision | Published |

### AppealWorkflowController

| Current state | Event | Guard | Action | Next state |
|---|---|---|---|---|
| Draft | submit | Appeal window open | Create case | Submitted |
| Submitted | assign | Reviewer available | Assign reviewer | UnderReview |
| UnderReview | requestInformation | More evidence required | Notify student | AwaitingInformation |
| AwaitingInformation | provideInformation | Response before deadline | Attach response | UnderReview |
| UnderReview | approve | Reason substantiated | Trigger result correction | Approved |
| UnderReview | reject | Reason not substantiated | Record rationale | Rejected |
| Draft/Submitted | withdraw | Requested by student before decision | Close case | Withdrawn |

## Communication-diagram updates for state-dependent controls

- UC-02 and UC-06 include explicit `RoundLifecycleController` transitions.
- UC-04 and UC-05 include `ReportWorkflowController` transitions.
- UC-07 includes `PeerEvaluationWorkflowController` transitions.
- UC-09, UC-10, and UC-11 include `ResultWorkflowController` transitions and invalidation/recalculation behavior.
- UC-11 includes the complete `AppealWorkflowController` decision path.
- Transition commands include guards and audit messages so state changes are visible in the interaction model.

## Concurrency and failure handling

- Controllers pass the entity version in mutation commands. A mismatched version returns a conflict and requires refresh.
- Submission, notification, export, calculation, and publication commands use idempotency keys.
- File uploads complete only after checksum and malware-scan status are valid.
- A failed external notification does not roll back a committed business transaction; it creates a retryable delivery record.
- Calculation and assignment jobs write progress checkpoints and can resume safely.
- A state transition and its audit event are persisted in the same transaction.
