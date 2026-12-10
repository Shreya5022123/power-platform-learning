# Power Automate Fundamentals

## 1. What is Power Automate?

Microsoft Power Automate is a low-code automation platform used to automate repetitive tasks and business processes by connecting different applications, services and data sources.

It allows users to create workflows called **Flows** that execute automatically, manually or on a scheduled basis.

### Example

In an Insurance Claim Management System:

1. A customer submits an insurance claim through Power Apps.
2. The claim is stored in Dataverse.
3. Power Automate detects the new claim.
4. The claim is routed for review.
5. The reviewer receives a notification.
6. The customer receives a confirmation.

## 2. Why use Power Automate?

- Automates repetitive business processes.
- Reduces manual effort and human errors.
- Connects Microsoft and third-party applications.
- Supports notifications, approvals and data updates.
- Improves workflow consistency.
- Integrates with Power Apps and Dataverse.

## 3. Power Automate in Power Platform

| Component | Purpose |
|---|---|
| Power Apps | Builds user interfaces and applications. |
| Dataverse | Stores and manages business data. |
| Power Automate | Automates business processes. |
| Power BI | Analyzes and visualizes business data. |
| Power Pages | Creates external-facing business websites. |

### How they work together

Power Apps → Dataverse → Power Automate → Notifications / Approvals / Updates

## 4. Important Power Automate concepts

| Concept | Description |
|---|---|
| Flow | A sequence of automated steps. |
| Trigger | Event that starts a flow. |
| Action | Operation performed by a flow. |
| Connector | Connects Power Automate to an application or service. |
| Dynamic Content | Data obtained from previous steps. |
| Expression | Formula used to manipulate or calculate values. |
| Run History | Records previous flow executions. |

## 5. Connectors

Connectors allow Power Automate to communicate with external applications and services.

Examples:

- Microsoft Dataverse
- SharePoint
- Outlook
- Microsoft Teams
- Excel Online
- SQL Server

### Connector types

- Standard connectors: Common services available under standard connector licensing.
- Premium connectors: Connectors requiring premium licensing.
- Custom connectors: Connect to APIs and custom services.

Connector availability and licensing depend on the user's Power Automate plan and environment.

## 6. Cloud Flows vs Desktop Flows

| Cloud Flows | Desktop Flows |
|---|---|
| Automate cloud-based services. | Automate desktop applications. |
| Use triggers and actions. | Use UI interactions and desktop automation. |
| Example: Send an email when a claim is created. | Example: Automate data entry into a legacy desktop application. |

## 7. Common business use cases

- Automated email notifications.
- Employee onboarding.
- Leave approval workflows.
- Invoice processing.
- Insurance claim processing.
- Data synchronization.
- Scheduled reports.

## 8. Key takeaway

Power Automate connects applications and automates business processes using triggers, actions, connectors and workflow logic.
