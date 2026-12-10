# Variables and Expressions in Power Automate

## 1. Variables

Variables store temporary values that can be reused and modified during a flow execution.

### Why use variables?

- Store values for later actions.
- Perform calculations.
- Maintain counters.
- Track processing states.
- Store collections of records.

## 2. Variable types

| Type | Description | Example |
|---|---|---|
| String | Text | Claim Number |
| Integer | Whole number | Number of claims |
| Float | Decimal number | Claim Amount |
| Boolean | True or False | ReviewRequired |
| Array | Collection of values | List of claim numbers |
| Object | Structured data | Customer information |

## 3. Initialize Variable

The Initialize variable action creates a variable.

Configuration example:

| Field | Value |
|---|---|
| Name | ClaimAmount |
| Type | Float |
| Value | Claim Amount (Dynamic Content) |

Another example:

| Field | Value |
|---|---|
| Name | ReviewRequired |
| Type | Boolean |
| Value | false |

Initialize variables before using them in other actions.

## 4. Set Variable

Set Variable changes the current value of an existing variable.

Example:

Inside the high-value claim branch:

| Field | Value |
|---|---|
| Name | ReviewRequired |
| Value | true |

## 5. Increment and Decrement Variable

These actions increase or decrease a numeric variable.

Example:

Initialize:

```text
ClaimCount = 0
```

Inside Apply to each:

- Increment ClaimCount by 1.

At the end, the variable contains the number of processed records.

## 6. Append to Variable

Append to Array Variable adds an item to an existing array.

Append to String Variable adds text to an existing string.

Example:

Array variable:

```json
[
  "CLM-001",
  "CLM-002",
  "CLM-003"
]
```

Use cases:
- Collect claim numbers.
- Build lists of processed records.
- Store results from multiple operations.

## 7. Expressions

Expressions are formulas used to perform calculations, manipulate strings, work with dates and access data.

### Mathematical functions

| Function | Purpose |
|---|---|
| `add(a,b)` | Addition |
| `sub(a,b)` | Subtraction |
| `mul(a,b)` | Multiplication |
| `div(a,b)` | Division |
| `mod(a,b)` | Remainder |

Examples:

```text
add(100, 200)
```

```text
mul(variables('ClaimAmount'), 0.18)
```

```text
div(1000, 2)
```

## 8. String functions

| Function | Purpose |
|---|---|
| `concat()` | Combine strings |
| `toUpper()` | Convert to uppercase |
| `toLower()` | Convert to lowercase |
| `trim()` | Remove surrounding whitespace |
| `length()` | Get length |
| `replace()` | Replace text |
| `substring()` | Extract part of a string |

Examples:

```text
concat('Claim Number: ', 'CLM-001')
```

```text
toUpper('submitted')
```

```text
length('Insurance')
```

## 9. Date and time functions

| Function | Purpose |
|---|---|
| `utcNow()` | Current UTC date and time |
| `formatDateTime()` | Format a date |
| `addDays()` | Add days |
| `addHours()` | Add hours |
| `convertTimeZone()` | Convert between time zones |

Examples:

```text
utcNow()
```

```text
formatDateTime(utcNow(), 'dd-MM-yyyy')
```

```text
addDays(utcNow(), 7)
```

## 10. Logical functions

| Function | Purpose |
|---|---|
| `equals()` | Compare values |
| `and()` | All conditions must be true |
| `or()` | At least one condition must be true |
| `not()` | Reverse a Boolean value |
| `if()` | Return a value based on a condition |
| `empty()` | Check whether a value is empty |

Example:

```text
if(
    greater(variables('ClaimAmount'), 100000),
    'Additional Review',
    'Standard Review'
)
```

## 11. Referencing variables

Use:

```text
variables('ClaimAmount')
```

This retrieves the current value of the variable.

To access an action's output, use:

```text
outputs('Compose')
```

To access a field from a trigger:

```text
triggerOutputs()?['body/pt_claimnumber']
```

The field's logical name must be verified in the actual Dataverse schema.

## 12. Important rules

- Initialize a variable before using it.
- Variable names should be meaningful.
- Variables exist within a flow run.
- Variables should be initialized outside loops when they need to accumulate values across iterations.
- Avoid unnecessary variables when Compose or direct Dynamic Content is sufficient.
- Be careful when using shared variables in parallel branches.

## 13. Key takeaway

Variables store values, while expressions calculate, transform and manipulate data during flow execution.
