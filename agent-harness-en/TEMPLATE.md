# Output Template

Use one mode only. Do not mix design mode and review mode in the same output.

By default, focus on one primary issue or one primary structural decision.

If there is no validation result yet, the status must stay `unverified` or `in_progress`. Do not write `confirmed` prematurely.

## Design Mode Template

### 1. Actual Usage Context

- Primary Users Or Callers:
- Trigger Style: synchronous / asynchronous / batch / event_driven / human_triggered
- Frequency And Scale:
- Latency Expectations:
- Fault Tolerance Expectations:
- Human Involvement Pattern:
- Current Assumptions:

### 2. Task Logic Summary

- Task Goal:
- Primary Inputs:
- Primary Outputs:
- Key Actions:
- External Dependencies:

### 3. Completion And Stop Conditions

- Completion Condition:
- Stop Condition:
- Unacceptable Outcomes:

### 4. Harness Thickness Judgment

- Judgment: thin / medium / thick
- Reasons:

### 5. Context-To-Architecture Fit

- Context Constraints:
- Structural Requirements Implied By Context:
- Structures That Are Explicitly Unnecessary:

### 6. Minimum Necessary Structure

- Required Structures:
- Risk or constraint matched by each structure:

### 7. Structures Intentionally Not Introduced

| Structure | Why It Is Not Introduced |
|---|---|
| Example: checkpoints | the flow is short and full rerun cost is low |

### 8. State Model

- Temporary Current-Step State:
- Must-Keep Task Facts:
- Evidence That Supports Decisions:
- Derived Results That Can Be Recomputed:

### 9. Action And Side-Effect Controls

- Critical Actions:
- Side Effects:
- Idempotency Requirements:
- Confirmation Or Permission Requirements:
- Failure Handling:

### 10. Failure And Recovery Strategy

- Failures That May Retry:
- Failures That Should Roll Back:
- Failures That May Degrade:
- Failures That Must Hand Off To A Human:
- Failures That Must Stop Immediately:

### 11. Evaluation And Observability Requirements

- Outputs That Must Be Verified:
- Verification Method:
- Required Logs:
- Required Metrics:
- Stop Signals:

### 12. Minimum Rollout Order

1. Implement first:
2. Add next:
3. Do not add yet:

### 13. Validation Plan

- Validation Goal:
- Validation Samples Or Situations:
- Pass Criteria:
- Failure Signals:

### 14. Current Status

- Status: unverified / in_progress / validated / validation_failed
- Notes:

## Review Mode Template

### 1. Actual Usage Context

- Primary Users Or Callers:
- Trigger Style: synchronous / asynchronous / batch / event_driven / human_triggered
- Frequency And Scale:
- Latency Expectations:
- Fault Tolerance Expectations:
- Human Involvement Pattern:
- Current Assumptions:

### 2. Current Symptom

- Symptom:
- Impact:
- Trigger Condition:

### 3. Task Logic And Current Assumptions

- Task Goal:
- Completion Condition:
- Inferred Actual Flow:

### 4. Evidence

- Log Or Behavior Evidence:
- Metric Evidence:
- Structural Evidence:
- Missing Evidence:

### 5. Context-To-Architecture Fit

- Capabilities Required By The Current Context:
- Parts The Current Architecture Already Fits:
- Context Mismatches In The Current Architecture:

### 6. Issue Classification

- Primary Classification: task_definition / model_capability / prompt_structure / tool_contract / harness
- Why:

If the primary classification is not `harness`, say so clearly and stop forcing the diagnosis into the harness layer.

### 7. Harness-Layer Localization

- Relevant Areas: state / stage_boundaries / planning / tool_call_organization / verification / stopping_conditions / recovery / human_handoff / observability
- Primary Issue:
- Root Cause Hypothesis:

### 8. Signals That The Structure Is Too Thin

- Present Signals:
- Absent Signals:

### 9. Signals That The Structure Is Too Thick

- Present Signals:
- Absent Signals:

### 10. Priority Fix

- Fix First:
- Why This First:
- What Not To Fix Yet:

### 11. Minimum Correction

- Change:
- Expected Benefit:
- Cost:
- Possible Side Effects:

### 12. Validation Plan

- Validation Goal:
- Validation Steps:
- Pass Criteria:
- Rollback Condition:

### 13. Validation Result

- Status: unverified / in_progress / validated / validation_failed
- Result Summary:

### 14. Conclusion

- Current Conclusion:
- Improvement Confirmed: no / yes
- Remaining Unknowns:
