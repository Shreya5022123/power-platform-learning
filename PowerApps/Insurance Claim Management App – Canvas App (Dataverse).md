# # Insurance Claim Management App – Canvas App (Dataverse)

A practical implementation of a 4-screen Insurance Claim Management application using **Microsoft Power Apps Canvas App and Dataverse**.

The application supports Create, Read, Update and Delete (CRUD) operations, claim filtering, record selection, details viewing and claim status management.

---

## 1. App Structure

| Screen | Purpose |
|---|---|
| `HomeScreen` | Dashboard |
| `ClaimSubmissionScreen` | Submit a new claim |
| `MyClaimsScreen` | View and filter claims |
| `ClaimDetailsScreen` | View, edit and delete a selected claim |

**Dataverse Table:** `Insurance Claims`

---

## 2. Home Screen
<img width="1091" height="620" alt="image" src="https://github.com/user-attachments/assets/84a5ee01-5610-417e-923d-35bc2e566755" />

### Controls

- `lblAppTitle`
- `lblWelcome`
- `btnSubmitClaim`
- `btnViewClaims`
- `lblTotalClaims`

### Power Fx Formulas

**Welcome Message – `lblWelcome.Text`**

```powerfx
"Welcome, " & User().FullName
```

**Total Claims – `lblTotalClaims.Text`**

```powerfx
"Total Claims: " & CountRows('Insurance Claims')
```

**Submit Claim – `btnSubmitClaim.OnSelect`**

```powerfx
NewForm(frmClaim);
Navigate(ClaimSubmissionScreen)
```

**View Claims – `btnViewClaims.OnSelect`**

```powerfx
Navigate(MyClaimsScreen)
```

---

## 3. Claim Submission Form
<img width="1068" height="599" alt="image" src="https://github.com/user-attachments/assets/324432c9-32fc-412e-8185-20488759d4ca" />

### Form Configuration – `frmClaim`

| Property | Value |
|---|---|
| DataSource | `'Insurance Claims'` |
| DefaultMode | `FormMode.New` |

### Fields

- Claim Amount
- Claim Date
- Insurance Policy
- Description
- Claim Status (default: Submitted)
- Claim Number (Dataverse Autonumber)

**Note:** Claim Number is generated automatically by Dataverse. Claim Status defaults to Submitted during initial claim creation.

### Submit Button – `OnSelect`

```powerfx
SubmitForm(frmClaim)
```

### Form – `OnSuccess`

```powerfx
Notify(
    "Claim submitted successfully!",
    NotificationType.Success
);
ResetForm(frmClaim);
Navigate(MyClaimsScreen)
```

### Form – `OnFailure`

```powerfx
Notify(
    "Submission failed: " & frmClaim.Error,
    NotificationType.Error
)
```

---

## 4. My Claims Screen
<img width="1057" height="578" alt="image" src="https://github.com/user-attachments/assets/29a2cf8a-9d99-4873-8838-d9d17d4478bf" />

### Status Dropdown – `drpClaimStatus`

**Items**

```powerfx
[
    "All",
    "Submitted",
    "Under Review",
    "Approved",
    "Rejected",
    "Settled"
]
```

**Default**

```powerfx
"All"
```

**OnVisible – Screen**

```powerfx
Reset(drpClaimStatus)
```

### Gallery – `galClaims`

**Items**

```powerfx
If(
    drpClaimStatus.Selected.Value = "All",
    'Insurance Claims',
    Filter(
        'Insurance Claims',
        Text('Claim Status') = drpClaimStatus.Selected.Value
    )
)
```

This formula displays all claims when All is selected and filters records based on the selected claim status.

### Gallery Fields

| Field | Formula |
|---|---|
| Claim Number | `ThisItem.'Claim Number'` |
| Claim Amount | `ThisItem.'Claim Amount'` |
| Claim Date | `ThisItem.'Claim Date'` |
| Claim Status | `ThisItem.'Claim Status'` |

### Select a Claim – Gallery `OnSelect`

```powerfx
Navigate(
    ClaimDetailsScreen,
    ScreenTransition.None,
    {locSelectedClaim: ThisItem}
)
```

The selected record is passed to ClaimDetailsScreen using the context variable `locSelectedClaim`.

---

## 5. Claim Details Screen
<img width="1063" height="585" alt="image" src="https://github.com/user-attachments/assets/cfab5242-f48c-4a42-bb99-0680469c17db" />


### Edit Form – `frmClaimDetails`

| Property | Value |
|---|---|
| DataSource | `'Insurance Claims'` |
| Item | `locSelectedClaim` |
| DefaultMode | `FormMode.View` |

### Edit Button – `OnSelect`

```powerfx
EditForm(frmClaimDetails)
```

### Save Button – `OnSelect`

```powerfx
SubmitForm(frmClaimDetails)
```

### Cancel Button – `OnSelect`

```powerfx
ResetForm(frmClaimDetails);
ViewForm(frmClaimDetails)
```

### Form – `OnSuccess`

```powerfx
Notify(
    "Claim updated successfully!",
    NotificationType.Success
);
ViewForm(frmClaimDetails)
```

### Form – `OnFailure`

```powerfx
Notify(
    "Update failed: " & frmClaimDetails.Error,
    NotificationType.Error
)
```

### Button Visibility Rules

| Button | Visible Property |
|---|---|
| Edit | `frmClaimDetails.Mode = FormMode.View` |
| Save | `frmClaimDetails.Mode = FormMode.Edit` |
| Cancel | `frmClaimDetails.Mode = FormMode.Edit` |

### Back Button – `OnSelect`

```powerfx
Back()
```

---

## 6. Delete Claim

### Delete Button – `OnSelect`

```powerfx
Remove(
    'Insurance Claims',
    locSelectedClaim
);

Notify(
    "Claim deleted successfully!",
    NotificationType.Success
);

Navigate(MyClaimsScreen)
```

---

## 7. Data Refresh

### MyClaimsScreen – `OnVisible`

```powerfx
Refresh('Insurance Claims')
```

This refreshes the Dataverse data source whenever the user navigates back to the claims screen.

---

## 8. Features Implemented

- Dynamic welcome message using `User()`.
- Total claim count using `CountRows()`.
- Screen navigation using `Navigate()`.
- New, View and Edit form modes.
- Dataverse Autonumber for Claim Number.
- Claim submission using `SubmitForm()`.
- Gallery-based claim listing using `ThisItem`.
- Status filtering using `Filter()` and `Text()`.
- Context variables for passing selected records.
- Edit, Save and Cancel functionality.
- Record deletion using `Remove()`.
- Dataverse data refresh using `Refresh()`.
- Success and error notifications using `Notify()`.

---

## 9. Practical Outcome

Successfully developed a basic Insurance Claim Management Canvas App integrated with Dataverse.

**Implemented workflow:**

1. User opens the Home Dashboard.
2. User submits a new insurance claim.
3. Dataverse generates the Claim Number.
4. User views claims in the gallery.
5. User filters claims by status.
6. User selects a claim to view its details.
7. User edits and saves the selected claim.
8. User can delete a claim.
9. Gallery data refreshes when returning to My Claims.

**Technologies:** Microsoft Power Apps, Canvas Apps, Dataverse, Power Fx. (Dataverse)

A practical implementation of a 4-screen Insurance Claim Management application using **Microsoft Power Apps Canvas App and Dataverse**.

The application supports Create, Read, Update and Delete (CRUD) operations, claim filtering, record selection, details viewing and claim status management.

---

## 1. App Structure

| Screen | Purpose |
|---|---|
| `HomeScreen` | Dashboard |
| `ClaimSubmissionScreen` | Submit a new claim |
| `MyClaimsScreen` | View and filter claims |
| `ClaimDetailsScreen` | View, edit and delete a selected claim |

**Dataverse Table:** `Insurance Claims`

---

## 2. Home Screen

### Controls

- `lblAppTitle`
- `lblWelcome`
- `btnSubmitClaim`
- `btnViewClaims`
- `lblTotalClaims`

### Power Fx Formulas

**Welcome Message – `lblWelcome.Text`**

```powerfx
"Welcome, " & User().FullName
```

**Total Claims – `lblTotalClaims.Text`**

```powerfx
"Total Claims: " & CountRows('Insurance Claims')
```

**Submit Claim – `btnSubmitClaim.OnSelect`**

```powerfx
NewForm(frmClaim);
Navigate(ClaimSubmissionScreen)
```

**View Claims – `btnViewClaims.OnSelect`**

```powerfx
Navigate(MyClaimsScreen)
```

---

## 3. Claim Submission Form

### Form Configuration – `frmClaim`

| Property | Value |
|---|---|
| DataSource | `'Insurance Claims'` |
| DefaultMode | `FormMode.New` |

### Fields

- Claim Amount
- Claim Date
- Insurance Policy
- Description
- Claim Status (default: Submitted)
- Claim Number (Dataverse Autonumber)

**Note:** Claim Number is generated automatically by Dataverse. Claim Status defaults to Submitted during initial claim creation.

### Submit Button – `OnSelect`

```powerfx
SubmitForm(frmClaim)
```

### Form – `OnSuccess`

```powerfx
Notify(
    "Claim submitted successfully!",
    NotificationType.Success
);
ResetForm(frmClaim);
Navigate(MyClaimsScreen)
```

### Form – `OnFailure`

```powerfx
Notify(
    "Submission failed: " & frmClaim.Error,
    NotificationType.Error
)
```

---

## 4. My Claims Screen

### Status Dropdown – `drpClaimStatus`

**Items**

```powerfx
[
    "All",
    "Submitted",
    "Under Review",
    "Approved",
    "Rejected",
    "Settled"
]
```

**Default**

```powerfx
"All"
```

**OnVisible – Screen**

```powerfx
Reset(drpClaimStatus)
```

### Gallery – `galClaims`

**Items**

```powerfx
If(
    drpClaimStatus.Selected.Value = "All",
    'Insurance Claims',
    Filter(
        'Insurance Claims',
        Text('Claim Status') = drpClaimStatus.Selected.Value
    )
)
```

This formula displays all claims when All is selected and filters records based on the selected claim status.

### Gallery Fields

| Field | Formula |
|---|---|
| Claim Number | `ThisItem.'Claim Number'` |
| Claim Amount | `ThisItem.'Claim Amount'` |
| Claim Date | `ThisItem.'Claim Date'` |
| Claim Status | `ThisItem.'Claim Status'` |

### Select a Claim – Gallery `OnSelect`

```powerfx
Navigate(
    ClaimDetailsScreen,
    ScreenTransition.None,
    {locSelectedClaim: ThisItem}
)
```

The selected record is passed to ClaimDetailsScreen using the context variable `locSelectedClaim`.

---

## 5. Claim Details Screen

### Edit Form – `frmClaimDetails`

| Property | Value |
|---|---|
| DataSource | `'Insurance Claims'` |
| Item | `locSelectedClaim` |
| DefaultMode | `FormMode.View` |

### Edit Button – `OnSelect`

```powerfx
EditForm(frmClaimDetails)
```

### Save Button – `OnSelect`

```powerfx
SubmitForm(frmClaimDetails)
```

### Cancel Button – `OnSelect`

```powerfx
ResetForm(frmClaimDetails);
ViewForm(frmClaimDetails)
```

### Form – `OnSuccess`

```powerfx
Notify(
    "Claim updated successfully!",
    NotificationType.Success
);
ViewForm(frmClaimDetails)
```

### Form – `OnFailure`

```powerfx
Notify(
    "Update failed: " & frmClaimDetails.Error,
    NotificationType.Error
)
```

### Button Visibility Rules

| Button | Visible Property |
|---|---|
| Edit | `frmClaimDetails.Mode = FormMode.View` |
| Save | `frmClaimDetails.Mode = FormMode.Edit` |
| Cancel | `frmClaimDetails.Mode = FormMode.Edit` |

### Back Button – `OnSelect`

```powerfx
Back()
```

---

## 6. Delete Claim

### Delete Button – `OnSelect`

```powerfx
Remove(
    'Insurance Claims',
    locSelectedClaim
);

Notify(
    "Claim deleted successfully!",
    NotificationType.Success
);

Navigate(MyClaimsScreen)
```

---

## 7. Data Refresh

### MyClaimsScreen – `OnVisible`

```powerfx
Refresh('Insurance Claims')
```

This refreshes the Dataverse data source whenever the user navigates back to the claims screen.

---

## 8. Features Implemented

- Dynamic welcome message using `User()`.
- Total claim count using `CountRows()`.
- Screen navigation using `Navigate()`.
- New, View and Edit form modes.
- Dataverse Autonumber for Claim Number.
- Claim submission using `SubmitForm()`.
- Gallery-based claim listing using `ThisItem`.
- Status filtering using `Filter()` and `Text()`.
- Context variables for passing selected records.
- Edit, Save and Cancel functionality.
- Record deletion using `Remove()`.
- Dataverse data refresh using `Refresh()`.
- Success and error notifications using `Notify()`.

---

## 9. Practical Outcome

Successfully developed a basic Insurance Claim Management Canvas App integrated with Dataverse.

**Implemented workflow:**

1. User opens the Home Dashboard.
2. User submits a new insurance claim.
3. Dataverse generates the Claim Number.
4. User views claims in the gallery.
5. User filters claims by status.
6. User selects a claim to view its details.
7. User edits and saves the selected claim.
8. User can delete a claim.
9. Gallery data refreshes when returning to My Claims.

**Technologies:** Microsoft Power Apps, Canvas Apps, Dataverse, Power Fx.
