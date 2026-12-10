# Loops and Data Operations in Power Automate

## 1. Apply to Each

Apply to each processes every item in an array or collection.

It is commonly used when List rows returns multiple Dataverse records.

### Example

Retrieve all pending insurance claims and process each one.

Flow:

1. List rows from Insurance Claims.
2. Select `value` as the Apply to each input.
3. Process each claim inside the loop.
4. Send notifications or update records as required.

Expression:

```text
body('List_rows')?['value']
```

The input must be an array.

## 2. Understanding arrays

An array is a collection containing multiple values or objects.

Example:

```json
[
  {
    "claimNumber": "CLM-001",
    "amount": 50000
  },
  {
    "claimNumber": "CLM-002",
    "amount": 150000
  }
]
```

Each item represents one claim.

## 3. Current item inside Apply to each

Inside a loop, use the current item's dynamic content to access its fields.

Example expressions:

```text
item()?['claimNumber']
```

```text
item()?['amount']
```

When referencing a named outer loop from a nested loop:

```text
items('Apply_to_each')?['claimNumber']
```

Use the actual action name in your flow.

## 4. Filter Array

Filter Array filters an existing array based on specified conditions.

Example:

From a collection of claims, retrieve only claims with an amount greater than ₹1,00,000.

Configuration:

- From: `value` from List rows.
- Condition: Claim Amount is greater than 100000.

It returns a smaller array containing only matching records.

## 5. Select

Select transforms an array by choosing, renaming or mapping fields.

Example:

Original data:

```json
[
  {
    "claimNumber": "CLM-001",
    "amount": 50000,
    "status": "Submitted"
  }
]
```

Select mapping:

```json
{
  "Claim ID": "claimNumber",
  "Claim Amount": "amount"
}
```

The output contains only the selected fields with the specified names.

## 6. Join

Join combines array elements into a single text string using a delimiter.

Example:

Input:

```json
[
  "CLM-001",
  "CLM-002",
  "CLM-003"
]
```

Delimiter:

```text
, 
```

Output:

```text
CLM-001, CLM-002, CLM-003
```

Useful for creating email summaries.

## 7. Create HTML Table

Converts an array of records into an HTML table.

Example:

Create a daily report of pending insurance claims and send it to the review team.

## 8. Create CSV Table

Converts an array of records into CSV format.

Useful for:
- Exporting records.
- Creating spreadsheet-compatible reports.
- Sharing data with other systems.

## 9. Parse JSON

Parse JSON converts JSON data into structured fields that can be selected through Dynamic Content.

Common configuration:
- Content: JSON output from a previous action.
- Schema: Defines the expected JSON structure.

Useful when working with HTTP responses and APIs.

## 10. Do until

Do until repeats a set of actions until a specified condition becomes true.

Example:

Check whether a claim has been approved. Continue checking until the status changes or a maximum iteration limit is reached.

Configure appropriate limits and delays to avoid excessive executions.

## 11. Apply to each vs Filter Array

| Apply to each | Filter Array |
|---|---|
| Processes each item. | Filters items. |
| Executes actions for every item. | Returns matching items. |
| Used for record-by-record processing. | Used to reduce a collection. |

## 12. Important distinction

| Value | Data type | Suitable for Apply to each? |
|---|---|---|
| `value` from List rows | Array | Yes |
| Claim Number | String | No |
| Claim Amount | Number | No |
| Claim Status Choice value | Integer | No |
| Array variable | Array | Yes |

A single Dataverse Choice value is not an array. Do not pass it into Apply to each.

## 13. Best practices

- Filter records before processing them.
- Retrieve only necessary columns.
- Avoid unnecessary nested loops.
- Use pagination when a large result set must be processed.
- Configure loop concurrency carefully.
- Be cautious when multiple iterations update the same records or shared variables.

## 14. Key takeaway

Loops process collections, while Data Operations filter, transform, combine and structure data.
