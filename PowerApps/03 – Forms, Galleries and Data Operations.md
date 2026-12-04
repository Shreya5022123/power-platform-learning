# 03 – Forms, Galleries and Data Operations

## 1. Overview

Forms and galleries are important controls in Canvas Apps.

- **Forms** are used to create, view, and edit individual records.
- **Galleries** are used to display multiple records.
- **Data operations** allow users to create, retrieve, update, and delete records.

In the Insurance Claim Management app, forms handle claim submission while galleries display existing claims.

## 2. Forms in Power Apps

A Form connects to a data source and displays fields from a selected record.

### Types of Forms

| Form | Purpose |
|---|---|
| Edit Form | Create new records and edit existing records |
| Display Form | View records without editing |

An Edit Form supports three modes:

| Mode | Purpose |
|---|---|
| `FormMode.New` | Create a new record |
| `FormMode.Edit` | Edit an existing record |
| `FormMode.View` | View an existing record |

### Important Form Properties

| Property | Purpose |
|---|---|
| `DataSource` | Specifies the connected table |
| `Item` | Specifies the record displayed |
| `DefaultMode` | Sets the form's default mode |
| `Mode` | Returns the current form mode |
| `Valid` | Indicates whether the form's inputs pass validation |
| `Error` | Provides the last submission error |
| `OnSuccess` | Runs after successful submission |
| `OnFailure` | Runs when submission fails |

### Example – Configure a Claim Form

Insert an Edit Form and rename it:

```text
frmClaim
```

Set its DataSource:

```powerfx
'Insurance Claim'
```

Set its DefaultMode:

```powerfx
FormMode.New
```

Add fields such as:
- Claim Amount
- Claim Date
- Insurance Policy
- Description
- Claim Status

The form generates Data Cards for the selected columns.

**Note:** Claim Number is an autonumber column in Dataverse, so it should be generated automatically rather than entered manually.

## 3. Form Functions

Power Apps provides functions to control form behaviour.

| Function | Purpose |
|---|---|
| `NewForm()` | Changes the form to New mode |
| `EditForm()` | Changes the form to Edit mode |
| `ViewForm()` | Changes the form to View mode |
| `SubmitForm()` | Validates and submits the form |
| `ResetForm()` | Resets the form to its initial state |

### Create a New Claim

```powerfx
NewForm(frmClaim);
Navigate(ClaimSubmissionScreen)
```

### Edit an Existing Claim

```powerfx
EditForm(frmClaim);
Navigate(ClaimSubmissionScreen)
```

### View an Existing Claim

```powerfx
ViewForm(frmClaim);
Navigate(ClaimDetailsScreen)
```

### Submit a Claim

Set the Submit button's OnSelect property:

```powerfx
If(
    frmClaim.Valid,
    SubmitForm(frmClaim),
    Notify(
        "Please complete the required fields",
        NotificationType.Error
    )
)
```

### Handle Successful Submission

Set the form's OnSuccess property:

```powerfx
Notify(
    "Claim submitted successfully",
    NotificationType.Success
);

ResetForm(frmClaim);
Navigate(MyClaimsScreen)
```

### Handle Submission Failure

Set the form's OnFailure property:

```powerfx
Notify(
    "Unable to submit claim: " & frmClaim.Error,
    NotificationType.Error
)
```

**Important:** `SubmitForm()` is asynchronous. Put success and failure logic in the form's `OnSuccess` and `OnFailure` properties instead of immediately navigating after calling `SubmitForm()`.

## 4. Galleries in Power Apps

A Gallery displays multiple records from a data source or collection.

Common uses:
- Displaying all claims.
- Showing pending claims.
- Listing insurance policies.
- Allowing users to select a record.

### Types of Galleries

- Vertical Gallery
- Horizontal Gallery
- Flexible Height Gallery

### Important Gallery Properties

| Property | Purpose |
|---|---|
| `Items` | Specifies the records displayed |
| `Selected` | Returns the selected record |
| `OnSelect` | Defines the action when an item is selected |

### Example – Display All Claims

Set the Gallery Items property:

```powerfx
'Insurance Claim'
```

Display fields from the current record:

```powerfx
ThisItem.'Claim Amount'
```

```powerfx
ThisItem.'Claim Date'
```

```powerfx
ThisItem.'Claim Status'
```

### Display Only Pending Claims

```powerfx
Filter(
    'Insurance Claim',
    'Claim Status' = 'Claim Status (Insurance Claims)'.'Under Review'
)
```

**Note:** The exact Choice option reference depends on the generated names in your app. Use IntelliSense to select the correct Dataverse Choice value. You can also use the form or gallery's generated field references.

### Search Claims

For a text search on a claim description:

```powerfx
Search(
    'Insurance Claim',
    txtSearch.Text,
    Description
)
```

The column name must match the actual column exposed by the connected data source. `Search()` is useful for text searches; use `Filter()` for conditions such as status or amount.

## 5. Selecting and Viewing a Claim

When a user selects a gallery item, the selected record can be passed to another screen.

Set the Gallery item's OnSelect property:

```powerfx
Set(varSelectedClaim, ThisItem);
Navigate(ClaimDetailsScreen)
```

Set the details form's properties:

```powerfx
DataSource = 'Insurance Claim'
```

```powerfx
Item = varSelectedClaim
```

```powerfx
DefaultMode = FormMode.View
```

The details screen now displays the selected claim.

## 6. Data Operations – CRUD

CRUD stands for:

- Create
- Read
- Update
- Delete

These are the four basic operations performed on application data.

| Operation | Power Apps approach |
|---|---|
| Create | `SubmitForm()` or `Patch()` |
| Read | Gallery, `Filter()`, `LookUp()` |
| Update | `SubmitForm()` in Edit mode or `Patch()` |
| Delete | `Remove()` or `RemoveIf()` |

### Create – Patch()

`Patch()` can create a new record directly.

```powerfx
Patch(
    'Insurance Claim',
    Defaults('Insurance Claim'),
    {
        'Claim Amount': 25000,
        'Claim Date': Today()
    }
)
```

This is a simplified example. Required lookup and Choice columns must also receive correctly typed values when the table requires them.

### Update – Patch()

Updates an existing record:

```powerfx
Patch(
    'Insurance Claim',
    varSelectedClaim,
    {
        'Claim Amount': 30000
    }
)
```

### Delete – Remove()

Removes a record from the connected data source:

```powerfx
Remove(
    'Insurance Claim',
    varSelectedClaim
)
```

**Important:** These operations can change actual Dataverse data. Test them in your Developer environment and use confirmation prompts before implementing delete actions.

## 7. Forms vs Galleries

| Feature | Form | Gallery |
|---|---|---|
| Main purpose | Work with one record | Display multiple records |
| Data display | Individual record | Collection of records |
| Common use | Submit or edit a claim | List existing claims |
| Selection | Uses `Item` | Uses `Selected` |
| Typical functions | `SubmitForm()`, `NewForm()` | `Filter()`, `LookUp()` |

## 8. Practical Workflow – Insurance Claim App

A typical claim management workflow:

```text
Home Screen
    |
    |-- Submit New Claim
    |       |
    |       v
    |   Claim Submission Screen
    |       |
    |       v
    |   Edit Form (frmClaim)
    |       |
    |       v
    |   SubmitForm()
    |       |
    |       v
    |   Dataverse – Insurance Claim
    |
    |-- View My Claims
            |
            v
        Claims Gallery
            |
            v
        Select a Claim
            |
            v
        Claim Details Screen
            |
            v
        Display Form
```

### Recommended Screen Structure

| Screen | Components | Purpose |
|---|---|---|
| HomeScreen | Labels, Buttons | App navigation |
| ClaimSubmissionScreen | Edit Form | Submit a new claim |
| MyClaimsScreen | Gallery, Search input | Display and search claims |
| ClaimDetailsScreen | Display Form | View selected claim |

## 9. Important Points

- Forms are used to create, view, and edit individual records.
- Galleries display multiple records.
- `SubmitForm()` submits data through a form.
- `Patch()` provides more direct control over creating and updating records.
- `Filter()` returns multiple matching records.
- `LookUp()` returns the first matching record.
- `ThisItem` refers to the current gallery record.
- `Gallery.Selected` returns the selected record.
- Use `OnSuccess` and `OnFailure` to handle form submission results.
- Dataverse Choice and Lookup columns require correctly typed values.

## 10. Key Takeaway

Forms and galleries are the foundation of data-driven Canvas Apps.

A form handles an individual record, while a gallery displays multiple records. Together with Power Fx data operations, they allow users to build applications that create, retrieve, update, and delete Dataverse records.
