# Types of Flows in Power Automate

Power Automate supports different flow types depending on how and when automation should execute.

## 1. Automated Cloud Flow

An Automated Cloud Flow starts automatically when a specific event occurs.

**Examples:**
- A new row is added to Dataverse.
- A file is uploaded to SharePoint.
- An email is received.
- A record is modified.

### Insurance example

When a new insurance claim is created in Dataverse:
1. Trigger detects the new claim.
2. Claim details are retrieved.
3. Claim amount is checked.
4. Review team receives a notification.

**Trigger:** When a row is added, modified or deleted.

## 2. Instant Cloud Flow

An Instant Cloud Flow is started manually by a user.

It can be triggered through:
- Power Automate mobile app.
- A button in Power Apps.
- A manual trigger in Power Automate.

**Insurance example:**

A claims officer selects a button to manually initiate a claim review notification.

## 3. Scheduled Cloud Flow

A Scheduled Cloud Flow runs at predefined intervals.

It can run:
- Every day.
- Every week.
- Every month.
- At a specified time or interval.

**Insurance example:**

Every morning, retrieve all pending claims and send a summary to the claims team.

## 4. Desktop Flow

Desktop flows automate tasks performed on a computer using robotic process automation (RPA).

**Examples:**
- Entering data into legacy applications.
- Automating repetitive desktop tasks.
- Extracting information from desktop software.

## 5. Comparison

| Feature | Automated | Instant | Scheduled |
|---|---|---|---|
| Execution | Event-based | Manual | Time-based |
| User interaction | Not required to start | Required | Not required to start |
| Example | New claim created | Officer clicks button | Daily pending claim report |

## 6. Choosing the right flow

| Requirement | Flow type |
|---|---|
| React when a claim is created | Automated |
| Manually trigger a review | Instant |
| Send a daily pending-claims report | Scheduled |
| Automate a legacy desktop application | Desktop Flow |

## 7. Key takeaway

Choose a flow based on what initiates the automation: an event, a user action, a schedule or a desktop task.
