# 03 – Variables, Collections and Functions

## 1. Overview

Power Apps uses variables and collections to temporarily store and manage data while an app is running.

They help maintain application state, pass information between screens, store records, and perform calculations.

## 2. Variables in Power Apps

Variables store values that can be reused in formulas.

### 2.1 Global Variables – `Set()`

- Available across all screens in the app.
- Created or updated using `Set()`.
- Useful for storing selected records, user information, and application-wide values.

**Syntax:**

```powerfx
Set(VariableName, Value)
```

**Example:**

```powerfx
Set(varUserName, User().FullName)
```

Display the variable:

```powerfx
"Welcome, " & varUserName
```

Store a selected claim:

```powerfx
Set(varSelectedClaim, ThisItem)
```

### 2.2 Context Variables – `UpdateContext()`

- Available only within the current screen.
- Created or updated using `UpdateContext()`.
- Useful for controlling screen-specific UI behaviour.

**Syntax:**

```powerfx
UpdateContext({VariableName: Value})
```

**Example:**

```powerfx
UpdateContext({showConfirmation: true})
```

Use it in a control's Visible property:

```powerfx
showConfirmation
```

Hide the confirmation message:

```powerfx
UpdateContext({showConfirmation: false})
```

### Global vs Context Variables

| Feature | Global Variable | Context Variable |
|---|---|---|
| Function | `Set()` | `UpdateContext()` |
| Scope | Entire app | Current screen |
| Common use | Selected record, user details | Pop-ups, screen-specific state |

## 3. Collections

Collections are temporary in-memory tables used to store multiple records.

They can be useful for:
- Storing temporary data.
- Creating sample data for testing.
- Manipulating records before submitting them.
- Maintaining temporary selections.

### 3.1 Collect()

Adds a record to a collection.

```powerfx
Collect(
    colClaims,
    {
        ClaimID: 101,
        ClaimAmount: 25000,
        ClaimStatus: "Submitted"
    }
)
```

### 3.2 ClearCollect()

Clears an existing collection and then adds records.

```powerfx
ClearCollect(
    colClaims,
    {
        ClaimID: 101,
        ClaimAmount: 25000,
        ClaimStatus: "Submitted"
    },
    {
        ClaimID: 102,
        ClaimAmount: 40000,
        ClaimStatus: "Under Review"
    },
    {
        ClaimID: 103,
        ClaimAmount: 15000,
        ClaimStatus: "Approved"
    }
)
```

### 3.3 Clear()

Removes all records from a collection but keeps the collection itself.

```powerfx
Clear(colClaims)
```

### 3.4 Remove()

Removes a specific record from a collection.

```powerfx
Remove(colClaims, First(colClaims))
```

**Important:** Collections are stored in memory and are not automatically saved to Dataverse. Use `Patch()` or `SubmitForm()` when you need to persist data.

## 4. Working with Records

A record represents a single row of data.

### ThisItem

Refers to the current record inside a Gallery or another record-based control.

Example:

```powerfx
ThisItem.ClaimAmount
```

Displays the claim amount of the current gallery item.

### First()

Returns the first record in a table or collection.

```powerfx
First(colClaims)
```

### Last()

Returns the last record.

```powerfx
Last(colClaims)
```

### LookUp()

Finds the first record that satisfies a condition.

```powerfx
LookUp(
    colClaims,
    ClaimID = 102
)
```

To retrieve only the claim amount:

```powerfx
LookUp(
    colClaims,
    ClaimID = 102,
    ClaimAmount
)
```

## 5. Useful Power Fx Functions

| Function | Purpose | Example |
|---|---|---|
| `IsBlank()` | Checks whether a value is blank | `IsBlank(txtAmount.Text)` |
| `IsEmpty()` | Checks whether a table has no records | `IsEmpty(colClaims)` |
| `CountRows()` | Counts records | `CountRows(colClaims)` |
| `Filter()` | Returns records matching a condition | `Filter(colClaims, ClaimAmount > 20000)` |
| `First()` | Returns the first record | `First(colClaims)` |
| `Last()` | Returns the last record | `Last(colClaims)` |
| `Today()` | Returns the current date | `Today()` |
| `Now()` | Returns the current date and time | `Now()` |
| `Value()` | Converts text to a number | `Value(txtAmount.Text)` |
| `Text()` | Converts a value into formatted text | `Text(Today(), "dd-mm-yyyy")` |
| `Reset()` | Resets a control to its default value | `Reset(txtAmount)` |
| `Notify()` | Displays a notification | `Notify("Saved", NotificationType.Success)` |

## 6. Practical Example – Claim Dashboard

Create a temporary collection containing sample claims:

```powerfx
ClearCollect(
    colClaims,
    {
        ClaimID: 101,
        ClaimAmount: 25000,
        ClaimStatus: "Submitted"
    },
    {
        ClaimID: 102,
        ClaimAmount: 40000,
        ClaimStatus: "Under Review"
    },
    {
        ClaimID: 103,
        ClaimAmount: 15000,
        ClaimStatus: "Approved"
    }
)
```

Set the Gallery Items property:

```powerfx
colClaims
```

Display the total number of claims:

```powerfx
CountRows(colClaims)
```

Display the selected claim amount:

```powerfx
galClaims.Selected.ClaimAmount
```

Store the selected claim:

```powerfx
Set(varSelectedClaim, galClaims.Selected)
```

Navigate to another screen:

```powerfx
Navigate(ClaimDetailsScreen)
```

## 7. Important Points

- `Set()` creates or updates a global variable.
- `UpdateContext()` creates or updates a screen-level variable.
- `Collect()` adds records to a collection.
- `ClearCollect()` clears and repopulates a collection.
- `ThisItem` refers to the current record in a Gallery.
- Collections are temporary and do not automatically persist data to Dataverse.
- Use `LookUp()` to retrieve a matching record and `Filter()` to retrieve multiple matching records.

## 8. When to Use What?

| Requirement | Recommended feature |
|---|---|
| Store selected claim across screens | Global variable |
| Show or hide a screen-specific popup | Context variable |
| Store temporary sample records | Collection |
| Display multiple records | Gallery |
| Retrieve one matching record | `LookUp()` |
| Retrieve multiple matching records | `Filter()` |

