# CRM Plugin – Execution Pipeline & Images

## 1. What is the Dynamics 365 Plugin Execution Pipeline?

The Plugin Execution Pipeline defines the sequence of stages through which Dataverse processes an operation before, during and after executing a plugin.

Whenever a user performs an operation such as Create, Update or Delete, Dataverse executes registered plugins according to the configured pipeline stage.

### Plugin Execution Stages

| Stage | Name | When It Runs | Common Use Case |
|---|---|---|---|
| 10 | Pre-Validation | Before the main database transaction | Input validation, business checks |
| 20 | Pre-Operation | Before the database operation | Modify Target data, apply business rules |
| 40 | Post-Operation | After the main database operation | Create related records, trigger follow-up operations |

**Important:**
- You select the execution stage while registering a plugin step.
- Stage 10 generally runs outside the main transaction, but can participate in a transaction depending on the operation.
- Stages 20 and 40 generally execute within the database transaction for synchronous plugins.
- Post-Operation can also run asynchronously.

## 2. Plugin Execution Pipeline Flow

```text
          User Action
      (Create / Update / Delete)
                |
                v
       Stage 10: Pre-Validation
                |
                v
       Stage 20: Pre-Operation
                |
                v
        Dataverse Database
          Operation
                |
                v
       Stage 40: Post-Operation
                |
                v
         Operation Complete
```

### 2.1 Pre-Validation (Stage 10)

- Executes before the main database transaction.
- Used to validate incoming data.
- Can prevent an operation from proceeding.
- Useful for checking business rules before database processing.

**Example:** Prevent creating a Contact if the email address is invalid.

### 2.2 Pre-Operation (Stage 20)

- Executes before Dataverse saves the record.
- Runs within the database transaction.
- Allows modification of the Target entity.
- Commonly used to apply business rules and set default values.

**Example:** Automatically convert a Contact's email address to lowercase before saving.

### 2.3 Post-Operation (Stage 40)

- Executes after the main database operation.
- The primary record has already been processed.
- Can access the created or updated record.
- Useful for creating related records and triggering additional operations.

**Example:** Create an audit record after a Contact's email address changes.

---

## 3. What are Pre-Images and Post-Images?

Entity Images are snapshots of Dataverse records captured at specific points during plugin execution.

They allow plugins to access record attributes that may not be included in the Target entity.

There are two main types:

| Image | Description | Common Usage |
|---|---|---|
| Pre-Image | Snapshot of the record before the operation | Compare old values |
| Post-Image | Snapshot of the record after the operation | Access updated values |

**Important:** Images must be configured during plugin step registration. They are not automatically available.

### 3.1 Pre-Image

A Pre-Image contains the record's values before the operation.

Used for:
- Comparing old and new values.
- Checking previous field values.
- Implementing audit logic.
- Detecting changes during Update operations.

**Example:**

A user changes a Contact's email address.

Before update:

```text
emailaddress1 = old@gmail.com
telephone1 = 9876543210
```

The Pre-Image contains the values before the update.

### 3.2 Post-Image

A Post-Image contains the record's values after the main database operation.

Used for:
- Accessing updated field values.
- Checking the final state of a record.
- Reading values populated during the operation.
- Implementing audit and follow-up logic.

**Example:**

After updating the Contact:

```text
emailaddress1 = new@gmail.com
telephone1 = 9876543210
```

The Post-Image contains the values after the update.

**Note:** Post-Images are available in Post-Operation, not Pre-Operation.

---

## 4. Why Are Entity Images Necessary?

The Target entity does not necessarily contain every attribute of the Dataverse record.

For example, suppose a Contact has these fields:

| Field | Existing Value |
|---|---|
| First Name | Rahul |
| Last Name | Sharma |
| Email | old@gmail.com |
| Phone | 9876543210 |
| City | Mumbai |

The user updates only the email address.

The Update Target may contain only:

```text
emailaddress1 = new@gmail.com
```

It will not necessarily contain the other existing fields.

If the plugin needs the old email, phone number or city, it can use the Pre-Image.

**Remember:**

- Target = Attributes included in the current operation.
- Pre-Image = Snapshot before the operation.
- Post-Image = Snapshot after the operation.

Images contain only the columns selected during registration, not automatically every column.

---

## 5. Example Plugin – Comparing Pre-Image and Post-Image

### Scenario

Whenever a Contact's email address changes, the plugin should detect the change and write the old and new email addresses to the Plugin Trace Log.

### C# Code

```csharp
using Microsoft.Xrm.Sdk;
using System;

public class ContactEmailAudit : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        // Get execution context
        IPluginExecutionContext context =
            (IPluginExecutionContext)serviceProvider.GetService(
                typeof(IPluginExecutionContext));

        // Get tracing service
        ITracingService trace =
            (ITracingService)serviceProvider.GetService(
                typeof(ITracingService));

        // Ensure this is an Update operation on Contact
        if (context.MessageName != "Update" ||
            context.PrimaryEntityName != "contact")
        {
            return;
        }

        // Read Pre-Image
        Entity preImage = null;

        if (context.PreEntityImages.Contains("PreImage"))
        {
            preImage = context.PreEntityImages["PreImage"];
        }

        // Read Post-Image
        Entity postImage = null;

        if (context.PostEntityImages.Contains("PostImage"))
        {
            postImage = context.PostEntityImages["PostImage"];
        }

        if (preImage == null || postImage == null)
        {
            trace.Trace("Required entity images are missing.");
            return;
        }

        // Get old and new email values
        string oldEmail =
            preImage.GetAttributeValue<string>("emailaddress1");

        string newEmail =
            postImage.GetAttributeValue<string>("emailaddress1");

        // Compare values
        if (oldEmail != newEmail)
        {
            trace.Trace(
                $"Email changed from {oldEmail} to {newEmail}");
        }
    }
}
```

### Plugin Code Explanation

#### 5.1 Reading the Pre-Image

```csharp
Entity preImage = context.PreEntityImages["PreImage"];
```

- Accesses the snapshot captured before the operation.
- `"PreImage"` is the image alias configured during registration.
- Contains the selected attributes before the update.

#### 5.2 Reading the Post-Image

```csharp
Entity postImage = context.PostEntityImages["PostImage"];
```

- Accesses the snapshot captured after the operation.
- `"PostImage"` is the configured image alias.
- Contains the selected attributes after the update.

#### 5.3 Getting Attribute Values

```csharp
string oldEmail =
    preImage.GetAttributeValue<string>("emailaddress1");

string newEmail =
    postImage.GetAttributeValue<string>("emailaddress1");
```

`GetAttributeValue<T>()` retrieves an attribute using its logical name and expected data type.

It returns the default value of the type if the attribute is absent.

For a string, the default value is `null`.

#### 5.4 Comparing Old and New Values

```csharp
if (oldEmail != newEmail)
{
    trace.Trace($"Email changed from {oldEmail} to {newEmail}");
}
```

- Compares the values before and after the update.
- Executes the tracing logic only when the values differ.
- Useful for tracking field-level changes.

---

## 6. Registering Entity Images

Entity Images must be configured while registering the plugin step.

For the Contact Email Audit example:

**Plugin Step Configuration**

| Setting | Value |
|---|---|
| Message | Update |
| Primary Entity | Contact |
| Stage | Post-Operation |
| Execution Mode | Synchronous |
| Pre-Image Alias | PreImage |
| Post-Image Alias | PostImage |

**Pre-Image Columns:**
- `emailaddress1`

**Post-Image Columns:**
- `emailaddress1`

The aliases used in the code must exactly match the aliases configured during registration.

**Important:** Register images only for the attributes your plugin needs. Avoid selecting unnecessary columns.

---

## 7. When to Use Which Stage and Image?

| Requirement | Recommended Stage / Image |
|---|---|
| Validate incoming data | Pre-Validation |
| Modify Target attributes before saving | Pre-Operation |
| Read previous field values | Pre-Image |
| Read updated field values | Post-Image |
| Compare old and new values | Pre-Image + Post-Image |
| Create related records after the main operation | Post-Operation |

---

## 8. Important Concepts to Remember

1. Dataverse executes plugins through a defined execution pipeline.
2. Stage 10 = Pre-Validation.
3. Stage 20 = Pre-Operation.
4. Stage 40 = Post-Operation.
5. Pre-Operation is commonly used to modify Target attributes.
6. Post-Operation is used for operations that depend on the main record being processed.
7. Target contains attributes included in the current request, not necessarily the complete record.
8. Pre-Image stores selected values before the operation.
9. Post-Image stores selected values after the operation.
10. Entity Images must be configured during plugin registration.
11. Image aliases in the code must match the registered aliases.
12. Pre/Post Images are particularly useful for Update operations.

## 9. Quick Revision

| Term | Meaning |
|---|---|
| Execution Pipeline | Sequence of stages in plugin execution |
| Pre-Validation | Stage 10 |
| Pre-Operation | Stage 20 |
| Post-Operation | Stage 40 |
| Target | Record data supplied in the current operation |
| Pre-Image | Snapshot before the operation |
| Post-Image | Snapshot after the operation |
| Image Alias | Name used to identify a registered image |
| Filtering Attributes | Columns that determine whether an Update plugin step should execute |
