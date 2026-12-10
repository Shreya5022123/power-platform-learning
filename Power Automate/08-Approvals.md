# Approvals in Power Automate

## 1. What are Approvals?

Approvals allow a flow to request a decision from one or more users before continuing a business process.

An approver can:
- Approve a request.
- Reject a request.
- Add comments.
- Review submitted information.

## 2. Approval actions

Power Automate provides approval actions such as:

| Action | Purpose |
|---|---|
| Start and wait for an approval | Creates an approval request and waits for a response. |
| Create an approval | Creates an approval request without immediately waiting. |
| Wait for an approval | Waits for a previously created approval to complete. |

## 3. Approval types

Common approval types include:

| Type | Description |
|---|---|
| Approve/Reject – First to respond | The first response determines the outcome. |
| Approve/Reject – Everyone must approve | All assigned approvers must approve. |
| Custom responses – Wait for one response | Approver selects from configured options. |
| Custom responses – Wait for all responses | Collects responses from all assigned approvers. |

Available options depend on the approval action.

## 4. Practical: Insurance Claim Approval

Business rule:

- Claims above ₹1,00,000 require additional approval.
- Claims at or below ₹1,00,000 follow the standard review process.

### Workflow

1. Customer submits a claim.
2. Dataverse stores the claim.
3. Power Automate checks the claim amount.
4. High-value claims are sent for approval.
5. Approver receives a notification.
6. Approver approves or rejects.
7. Dataverse Claim Status is updated.
8. Customer receives the appropriate notification.

## 5. Configure an approval

Add:

**Approvals → Start and wait for an approval**

Example configuration:

| Field | Value |
|---|---|
| Approval type | Approve/Reject – First to respond |
| Title | Insurance Claim Approval |
| Assigned to | Reviewer's email address |
| Details | Claim Number, Claim Amount and other relevant details |

Use Dynamic Content to populate the claim details.

## 6. Handle approval outcomes

After the approval action, add a Condition.

Check the approval Outcome.

**If Approve:**
- Update Claim Status to Approved.
- Notify the customer.
- Notify the claims team.

**If Reject:**
- Update Claim Status to Rejected.
- Notify the customer.
- Include rejection information where appropriate.

Use the actual outcome values returned by the approval action.

## 7. Approval comments

Approval responses can contain comments.

These can be used to:
- Record reviewer feedback.
- Communicate rejection reasons.
- Maintain an audit trail.

Store comments in an appropriate Dataverse field if the business process requires persistent tracking.

## 8. Parallel approvals

Parallel approvals allow multiple people to review a request at the same time.

Example:

A high-value claim may require:
- Claims Manager approval.
- Finance Department approval.

Configure the appropriate approval type based on whether all responses are required.

## 9. Sequential approvals

Sequential approvals require one approval to be completed before the next begins.

Example:

1. Claims Officer reviews the claim.
2. Claims Manager approves it.
3. Finance performs the final review.

## 10. Approval best practices

- Assign approvals to valid users or groups.
- Include relevant business details in the approval request.
- Define what happens when a request is rejected.
- Consider approval timeouts and escalation.
- Store approval outcomes and comments when required.
- Prevent duplicate approval requests.
- Use clear business rules to determine who can approve.

## 11. Key takeaway

Approvals enable human decisions to become part of automated business workflows.
