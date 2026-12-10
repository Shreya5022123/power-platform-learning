# Practical Project: Insurance Claim Automation

## 1. Project Overview

Build an automated Insurance Claim Management workflow using:

- Power Apps
- Microsoft Dataverse
- Power Automate

The purpose is to automate claim processing, review, approvals, notifications and status updates.

## 2. Architecture

```text
Customer
   |
   v
Power Apps Canvas App
   |
   v
Dataverse
(Insurance Claims)
   |
   v
Power Automate
   |
   v
Validate Claim
   |
   v
Check Claim Amount
   |
   +-----------------------+
   |                       |
   v                       v
Standard Review       Additional Review
   |                       |
   |                       v
   |                    Approval
   |                       |
   +-----------+-----------+
               |
               v
        Update Dataverse
               |
               v
       Notify Customer
```

## 3. Existing Dataverse tables

The project uses:

- Customer
- Insurance Policy
- Insurance Claims

The Insurance Claims table contains fields such as:

| Column | Purpose |
|---|---|
| Claim Number | Unique business reference, generated using Autonumber |
| Claim Amount | Amount requested by the customer |
| Claim Date | Date of claim |
| Insurance Policy | Related policy |
| Description | Claim details |
| Claim Status | Current claim processing status |

The exact schema names and data types should be verified in Dataverse.

## 4. Flow 1: New Claim Notification

**Flow type:** Automated Cloud Flow

**Trigger:** Microsoft Dataverse – When a row is added, modified or deleted.

Configuration:

| Field | Value |
|---|---|
| Change type | Added |
| Table name | Insurance Claims |
| Scope | Organization |

Actions:
1. Retrieve Claim Number using Dynamic Content.
2. Retrieve Claim Amount.
3. Retrieve Claim Status.
4. Send a claim submission notification.

## 5. Flow 2: Claim Validation and Routing

**Trigger:** New claim created in Dataverse.

### Step 1: Initialize variables

| Variable | Type | Initial value |
|---|---|---|
| ClaimAmount | Float | Claim Amount from trigger |
| ReviewRequired | Boolean | false |

### Step 2: Check claim amount

Condition:

```text
ClaimAmount > 100000
```

If yes:
- Set ReviewRequired to true.
- Route the claim for additional review.

If no:
- Continue with standard review.

### Step 3: Check claim status

Use Switch to handle different claim statuses.

Possible cases:
- Submitted
- Under Review
- Approved
- Rejected
- Settled

Ensure that the Switch uses the actual value returned by the Dataverse Choice column.

## 6. Flow 3: Approval Workflow

**Flow type:** Automated Cloud Flow or an approval stage in the existing flow.

Business rule:

Claims requiring additional review must receive approval.

Actions:
1. Start and wait for an approval.
2. Assign the request to the appropriate reviewer.
3. Include Claim Number and Claim Amount.
4. Check the approval outcome.

If approved:
- Update Claim Status to Approved.
- Send an approval notification.

If rejected:
- Update Claim Status to Rejected.
- Send a rejection notification.

Store reviewer comments if required.

## 7. Flow 4: Update Claim Status

Use Microsoft Dataverse – Update a row.

Configuration:

| Field | Value |
|---|---|
| Table name | Insurance Claims |
| Row ID | Unique identifier of the claim |
| Claim Status | Appropriate Choice option |

Use the GUID from the trigger or relevant Dataverse action.

Do not use Claim Number in place of Row ID.

Avoid overwriting unrelated columns.

## 8. Flow 5: Daily Pending Claims Report

**Flow type:** Scheduled Cloud Flow

Schedule:
- Run daily.

Actions:
1. List rows from Insurance Claims.
2. Filter for claims requiring attention.
3. Use Create HTML Table.
4. Send an email to the claims team.

Use OData Filter rows where practical to retrieve only the required records.

## 9. Error Handling

Use Scopes to organize the workflow.

### Try
- Retrieve claim.
- Validate data.
- Process approval.
- Update Dataverse.

### Catch
- Capture the error.
- Log the failure.
- Notify the administrator.

### Finally
- Perform required final logging or cleanup.

Configure Run After to handle failed and timed-out actions.

## 10. Testing Scenarios

| Test Case | Expected Result |
|---|---|
| Submit a new claim | Claim created in Dataverse |
| Submit claim below threshold | Standard review branch |
| Submit claim above threshold | Additional review branch |
| Approve a claim | Claim Status updated to Approved |
| Reject a claim | Claim Status updated to Rejected |
| Update a claim | Correct Dataverse record modified |
| Retrieve multiple claims | List rows returns matching records |
| Simulate an action failure | Error handling executes |

Test with different claim amounts and statuses.

## 11. Best Practices

- Use solution-aware flows.
- Use meaningful action names.
- Keep business rules separate and understandable.
- Avoid unnecessary Apply to each loops.
- Use GUIDs for Dataverse record identification.
- Validate data before updating records.
- Avoid duplicate notifications and approval requests.
- Handle failures explicitly.
- Use environment variables for configuration that differs between environments.
- Use connection references for solution deployment.
- Test flows in development before deploying to production.

## 12. Project Learning Outcomes

After completing this project, you should understand:

- Automated, Instant and Scheduled flows.
- Triggers and actions.
- Dynamic Content and expressions.
- Dataverse CRUD operations.
- Conditions and Switch.
- Variables and data operations.
- Apply to each and arrays.
- Approval workflows.
- Error handling and Run History.
- Solution-aware flow development.

## 13. Future Enhancements

- Add claim escalation based on processing time.
- Send reminders for pending approvals.
- Maintain a claim processing audit history.
- Add role-based approval routing.
- Integrate external APIs.
- Build reusable child flows.
- Add more advanced validation and exception handling.
