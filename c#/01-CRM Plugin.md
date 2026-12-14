
# CRM Plugin – Complete Notes (Single Example)

## 1. Example Plugin Code

```
using Microsoft.Xrm.Sdk;
using System;

public class ValidateEmailOnCreate : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // 1. Read execution context
        IPluginExecutionContext context =
            (IPluginExecutionContext)serviceProvider.GetService(
                typeof(IPluginExecutionContext));

        // 2. Tracing service for logging
        ITracingService trace =
            (ITracingService)serviceProvider.GetService(
                typeof(ITracingService));

        // 3. Dataverse service for CRUD operations
        IOrganizationServiceFactory serviceFactory =
            (IOrganizationServiceFactory)serviceProvider.GetService(
                typeof(IOrganizationServiceFactory));

        IOrganizationService service =
            serviceFactory.CreateOrganizationService(context.UserId);

        try
        {
            // 4. Read the target entity
            if (context.InputParameters.Contains("Target") &&
                context.InputParameters["Target"] is Entity entity)
            {
                // 5. Trigger logic only for Contact entity
                if (entity.LogicalName == "contact")
                {
                    // 6. Read field from Dataverse
                    if (entity.Contains("emailaddress1"))
                    {
                        string email = entity["emailaddress1"].ToString();

                        trace.Trace("Email received: " + email);

                        // 7. Validate field value
                        if (!email.Contains("@"))
                        {
                            throw new InvalidPluginExecutionException(
                                "Invalid email format.");
                        }
                    }
                }
            }
        }
        catch (Exception ex)
        {
            trace.Trace("Plugin Error: " + ex.Message);
            throw;
        }
    }
}
```

## 2. Plugin Code Explanation

### 2.1 Plugin Declaration

```
public class ValidateEmailOnCreate : IPlugin
```

- Implements the `IPlugin` interface.
- Mandatory interface for every Dataverse plugin.
- Dataverse calls the `Execute()` method when the registered plugin step runs.

### 2.2 Execute Method

```
public void Execute(IServiceProvider serviceProvider)
```

- Main entry point of the plugin.
- Receives `IServiceProvider`.
- Provides access to Dataverse services such as execution context, tracing service and organization service.

### 2.3 Execution Context

```
IPluginExecutionContext context =
    (IPluginExecutionContext)serviceProvider.GetService(
        typeof(IPluginExecutionContext));
```

Contains information about the current plugin execution:

- Entity name
- Message type (Create, Update, Delete)
- User ID
- Pipeline stage
- Input parameters
- Pre/Post entity images

**Think of it as the request object containing information about the current Dataverse operation.**

### 2.4 Tracing Service

```
ITracingService trace =
    (ITracingService)serviceProvider.GetService(
        typeof(ITracingService));
```

Used for:

- Logging execution details.
- Debugging plugin errors.
- Monitoring execution flow.

Trace messages can be viewed through Plugin Trace Logs when tracing is enabled.

### 2.5 Organization Service

```
IOrganizationServiceFactory serviceFactory =
    (IOrganizationServiceFactory)serviceProvider.GetService(
        typeof(IOrganizationServiceFactory));

IOrganizationService service =
    serviceFactory.CreateOrganizationService(context.UserId);
```

Provides access to Dataverse data operations.

Enables:

- Creating records.
- Updating records.
- Retrieving records.
- Deleting records.
- Querying Dataverse tables.

**Note:** The service is created using the current execution user's ID, so operations run under that user's security context.

### 2.6 Reading Target Entity

```
if (context.InputParameters.Contains("Target") &&
    context.InputParameters["Target"] is Entity entity)
```

- `Target` represents the record involved in the current operation.
- Commonly available for Create and Update messages as an `Entity`.
- For Delete, Target is generally an `EntityReference`.

Always verify that the parameter exists and check its type before accessing it.

### 2.7 Checking Logical Name

```
if (entity.LogicalName == "contact")
```

- Ensures the plugin logic executes only for the Contact table.
- Every Dataverse table has a logical name.
- Example: `contact`, `account`, `incident`.

### 2.8 Reading an Attribute

```
string email = entity["emailaddress1"].ToString();
```

- Attributes are accessed using their logical names.
- `Entity` stores attributes as key-value pairs.
- The value type depends on the Dataverse column type.

**Important:** An Update Target usually contains only the attributes included in the update request, not every column in the record.

### 2.9 Tracing Attribute Values

```
trace.Trace("Email received: " + email);
```

- Records the email value during plugin execution.
- Helps understand the execution flow.
- Useful for troubleshooting unexpected values.

### 2.10 Validation

```
if (!email.Contains("@"))
{
    throw new InvalidPluginExecutionException(
        "Invalid email format.");
}
```

- Checks whether the email contains `@`.
- Throws an exception if validation fails.
- Stops the current operation when executed in a synchronous transaction.
- Displays an error message to the user.

**Note:** This is a basic demonstration, not complete email validation.

### 2.11 Exception Handling

```
catch (Exception ex)
{
    trace.Trace("Plugin Error: " + ex.Message);
    throw;
}
```

Why rethrow the exception?

- Records the error in the trace log.
- Allows Dataverse to recognize the failure.
- Prevents the operation from silently continuing.

---

## 3. Quick Revision

| Component                         | Purpose                                |
| --------------------------------- | -------------------------------------- |
| `IPlugin`                         | Required plugin interface              |
| `Execute()`                       | Main execution method                  |
| `IServiceProvider`                | Provides access to plugin services     |
| `IPluginExecutionContext`         | Contains execution information         |
| `ITracingService`                 | Logging and debugging                  |
| `IOrganizationServiceFactory`     | Creates organization service instances |
| `IOrganizationService`            | Performs Dataverse CRUD operations     |
| `Target`                          | Record involved in the operation       |
| `LogicalName`                     | Identifies the Dataverse table         |
| `InvalidPluginExecutionException` | Reports a plugin validation failure    |

## 4. Important Concepts to Remember

1. Dataverse invokes the plugin; we do not manually call `Execute()`.
2. `Target` is not necessarily the complete database record.
3. Always check whether an attribute exists before accessing it.
4. Use `ITracingService` for debugging.
5. Use `IOrganizationService` for Dataverse CRUD operations.
6. Use `InvalidPluginExecutionException` to return meaningful validation errors.
7. Plugin execution depends on its registered message, stage and execution mode.
