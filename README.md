# Automated SharePoint Document Approval Workflow

A SharePoint document library integrated with Power Automate to provide a fully automated document approval system with email notifications, status tracking, and rejection comment storage.

---

## Architecture

```
┌──────────────────────────┐
│  User Uploads Document   │
│  to SharePoint Library   │
└────────────┬─────────────┘
             │  Trigger: Item Created / Modified
             ▼
┌──────────────────────────┐
│   Power Automate Flow    │
│   "Document Approval"    │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  Set Status → "Pending"  │
│  Notify Submitter        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  Send Approval Email     │
│  to Approver(s)          │
│  (Approve / Reject)      │
└────────────┬─────────────┘
             │
     ┌───────┴────────┐
     ▼                ▼
┌─────────┐     ┌──────────────┐
│Approved │     │  Rejected    │
│Status → │     │ Status →     │
│"Approved"│    │ "Rejected"   │
│Notify   │     │ Store Comment│
│Submitter│     │ Notify       │
└─────────┘     │ Submitter    │
                └──────────────┘
```

---

## Project Structure

```
2-sharepoint-approval-workflow
├── README.md
├── sharepoint
│   ├── document-library-schema.md     # List/Library column definitions
│   └── site-permissions.md            # Permission levels required
├── power-automate
│   ├── approval-flow.json             # Exported Power Automate flow
│   └── flow-overview.md               # Step-by-step flow description
└── docs
    ├── setup-guide.md                 # How to deploy
    └── user-guide.md                  # How to use
```

---

## SharePoint List Columns

| Column Name | Type | Description |
|---|---|---|
| Title | Single line of text | Document name |
| DocumentCategory | Choice | Policy / Procedure / Report / Contract |
| SubmittedBy | Person | Auto-populated from current user |
| SubmittedDate | Date/Time | Auto-populated on upload |
| ApprovalStatus | Choice | Draft / Pending / Approved / Rejected |
| ApproverName | Person | Assigned approver |
| ApprovalDate | Date/Time | When decision was made |
| RejectionComments | Multiple lines of text | Reason if rejected |
| ReviewDeadline | Date/Time | Auto-set to 5 working days |
| Version | Number | Document version number |

---

## Power Automate Flow Steps

### Trigger
- When an item is created or modified in the Documents library
- Condition: ApprovalStatus equals "Draft"

### Actions
1. **Update SharePoint item** — Set ApprovalStatus to "Pending"
2. **Send email to submitter** — "Your document has been submitted for approval"
3. **Start and wait for an approval** — Send to approver email
   - Approval type: First to respond
   - Title: "Document Approval Required: [Document Name]"
   - Details include document link, category, submitter
4. **Condition: Approved?**
   - **Yes branch:**
     - Update ApprovalStatus → "Approved"
     - Set ApprovalDate → current date
     - Send email to submitter: "Document approved"
   - **No branch:**
     - Update ApprovalStatus → "Rejected"
     - Update RejectionComments from approver response
     - Send email to submitter with rejection reason

---

## Email Templates

### Submission Confirmation
```
Subject: Document Submitted for Approval – [Document Name]

Your document "[Document Name]" has been submitted for approval.
Category: [Category]
Submitted: [Date]
Expected Decision By: [Deadline]

You will be notified once a decision has been made.
```

### Approval Notification
```
Subject: ✅ Document Approved – [Document Name]

Your document "[Document Name]" has been approved.
Approved By: [Approver Name]
Approval Date: [Date]
```

### Rejection Notification
```
Subject: ❌ Document Requires Revision – [Document Name]

Your document "[Document Name]" requires revision.
Rejected By: [Approver Name]
Comments: [Rejection Comments]

Please review the comments and resubmit.
```

---

## Setup Instructions

1. **Create SharePoint Site** — Team site or Communication site
2. **Create Document Library** — Add all columns listed above
3. **Set default value** — ApprovalStatus default = "Draft"
4. **Import Power Automate flow** from `power-automate/approval-flow.json`
5. **Update connections** — SharePoint site URL and email addresses
6. **Test with sample document upload**

---

## Skills Demonstrated
- SharePoint list/library design and column configuration
- Power Automate approval workflows
- Conditional logic and branching flows
- Email notification templates
- Business process automation
- SharePoint permissions management
