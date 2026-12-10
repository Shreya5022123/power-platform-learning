# Error Handling and Monitoring in Power Automate

## 1. Why error handling matters

A flow may fail because of:
- Invalid data.
- Missing required fields.
- Incorrect Row IDs.
- Permission issues.
- Connector failures.
- API timeouts.
- Invalid expressions.
- Unexpected data formats.

Error handling helps ensure that failures are identified and managed properly.

## 2. Run History

Run History displays previous flow executions.

It helps identify:
- Successful runs.
- Failed runs.
- Skipped actions.
- Execution duration.
- Error messages.
- Action inputs and outputs.

### Troubleshooting steps

1. Open the flow.
2. Select Run history.
3. Open the failed execution.
4. Select the failed action.
5. Inspect Inputs and Outputs.
6. Read the detailed error message.
7. Correct the configuration and test again.

A generic failure message is not enough to identify the root cause. Inspect the action's detailed Outputs.

## 3. Configure Run After

Configure Run After determines whether an action executes based on the result of a previous action.

Available conditions:

- Is successful.
- Has failed.
- Is skipped.
- Has timed out.

Example:

If sending an email fails, execute another action to notify an administrator.

## 4. Scopes

Scope groups multiple actions into a logical block.

Common scope-based pattern:

- Try
- Catch
- Finally

### Try Scope

Contains the main business operations.

Example:
- Get claim details.
- Check claim amount.
- Request approval.
- Update claim status.

### Catch Scope

Handles failures from the Try Scope.

Example:
- Capture error information.
- Notify the administrator.
- Record the failure.

Configure Catch to run after Try has failed or timed out.

### Finally Scope

Contains actions that should run after the main processing and error-handling stages, when configured appropriately.

Example:
- Send a final processing notification.
- Record completion details.

Configure Run After for the relevant outcomes.

## 5. Retry Policy

Retry Policy determines whether a failed operation should be attempted again.

Common strategies include:

| Strategy | Description |
|---|---|
| Default | Uses the connector's default retry behavior. |
| None | Does not retry automatically. |
| Exponential Interval | Increases the delay between retry attempts. |
| Fixed Interval | Uses a consistent delay between attempts. |

Retries are useful for temporary failures such as network issues.

They are not a solution for permanent failures such as invalid data or incorrect Row IDs.

## 6. Terminate

Terminate stops the flow.

Possible statuses:
- Succeeded.
- Failed.
- Cancelled.

Use it when a business rule determines that processing should stop.

## 7. Error logging

For important business workflows, maintain a record of failures.

An error log can contain:

| Field | Purpose |
|---|---|
| Flow Name | Identifies the flow |
| Record ID | Identifies the affected record |
| Error Message | Describes the failure |
| Action Name | Identifies the failed step |
| Timestamp | Records when it happened |
| Status | Tracks error resolution |

This can be implemented using a dedicated Dataverse error-log table.

Avoid storing sensitive information unnecessarily.

## 8. Common Power Automate errors

| Error | Possible cause |
|---|---|
| Invalid Row ID | Incorrect record GUID |
| Apply to each failed | Input is not an array |
| Invalid expression | Incorrect formula syntax |
| Update a row failed | Invalid field value or permissions |
| Unauthorized | Connection or access issue |
| Timeout | Operation took too long |
| Resource not found | Incorrect table or record reference |

## 9. Best practices

- Inspect detailed action outputs.
- Use Try/Catch/Finally-style scopes.
- Configure Run After correctly.
- Use retry policies for temporary failures.
- Log important failures.
- Avoid exposing sensitive data in error notifications.
- Test both successful and failed scenarios.
- Monitor critical flows regularly.

## 10. Key takeaway

Error handling and monitoring make automated workflows more reliable, maintainable and easier to troubleshoot.
