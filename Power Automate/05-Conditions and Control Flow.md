# Conditions and Control Flow in Power Automate

## 1. Conditions

A Condition evaluates whether a statement is true or false and executes different actions depending on the result.

It creates two branches:

- If yes: Executes when the condition is true.
- If no: Executes when the condition is false.

### Example: Insurance Claim Amount

Business rule:
- Claim Amount greater than ₹1,00,000 → Additional review.
- Claim Amount less than or equal to ₹1,00,000 → Standard review.

Configuration:

| Field | Value |
|---|---|
| Left value | Claim Amount (Dynamic Content) |
| Operator | is greater than |
| Right value | 100000 |

Actions:

**If yes**
- Set ReviewRequired to true.
- Notify the additional review team.

**If no**
- Set ReviewRequired to false.
- Continue with standard review.

## 2. Condition operators

| Operator | Meaning |
|---|---|
| is equal to | Values are equal |
| is not equal to | Values are different |
| is greater than | Left value is larger |
| is greater than or equal to | Left value is larger or equal |
| is less than | Left value is smaller |
| is less than or equal to | Left value is smaller or equal |
| contains | Checks whether a value contains another value |
| does not contain | Checks whether a value does not contain another value |
| starts with | Checks the beginning of text |
| ends with | Checks the ending of text |

Available operators depend on the data type.

## 3. AND and OR

AND and OR combine multiple conditions.

### AND

All conditions must be true.

Example:

- Claim Amount greater than ₹1,00,000.
- Claim Status equals Under Review.

Only when both are true does the flow execute the Yes branch.

### OR

At least one condition must be true.

Example:

- Claim Status equals Rejected.
- Claim Status equals Settled.

The condition evaluates to true if either statement is true.

| Operator | Evaluation |
|---|---|
| AND | All conditions must be true |
| OR | At least one condition must be true |

## 4. Nested Conditions

A nested condition is a Condition placed inside another Condition branch.

Example:

1. Check whether Claim Amount is greater than ₹1,00,000.
2. If yes, check whether the claim is Under Review.
3. If yes, request additional review.
4. Otherwise, continue the appropriate process.

Avoid excessive nesting. For complex logic, consider using Switch or separate child flows where appropriate.

## 5. Switch

Switch is used when one value can have multiple possible outcomes.

Example: Claim Status.

Configure:
- On: Claim Status from Dynamic Content.

Create cases:

| Case | Action |
|---|---|
| Submitted | Send submission notification |
| Under Review | Notify review team |
| Approved | Send approval notification |
| Rejected | Send rejection notification |
| Settled | Send settlement notification |
| Default | Handle an unexpected status |

### Condition vs Switch

| Condition | Switch |
|---|---|
| Evaluates logical statements. | Matches one value against multiple cases. |
| Supports comparisons and AND/OR. | Useful for multiple distinct values. |
| Example: Amount greater than 100000. | Example: Status equals Approved. |

For Dataverse Choice columns, verify whether the connector exposes labels or underlying integer values. Configure cases using the actual returned representation.

## 6. Terminate

Terminate stops the current flow execution.

Available statuses:

- Succeeded
- Failed
- Cancelled

Example:

If a claim fails a required validation, the flow can stop before sending it for approval.

Use Terminate only when the remaining workflow should not continue.

## 7. Configure Run After

Configure Run After controls whether an action executes based on the outcome of a previous action.

Possible outcomes:

- Is successful
- Has failed
- Is skipped
- Has timed out

Example:

If sending an email fails, execute another action to notify an administrator.

## 8. Practical Insurance Workflow

```text
New Claim Created
       |
       v
Check Claim Amount
       |
   +---+---+
   |       |
Above     Below/
100000    Equal
   |       |
   v       v
Additional Standard
Review    Review
   |       |
   +---+---+
       |
       v
Continue Processing
```

## 9. Best practices

- Use Conditions for business rules.
- Use Switch for multiple possible values.
- Use AND/OR to combine related conditions.
- Avoid unnecessary nested conditions.
- Use Terminate when processing must stop.
- Configure Run After for failure handling.

## 10. Key takeaway

Conditions and control flow determine how a flow behaves based on business rules and data values.
