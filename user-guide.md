# Setup Guide — SharePoint Document Approval Workflow

## Prerequisites
- SharePoint Online (Microsoft 365)
- Power Automate (included in M365)
- Site Owner or Site Collection Admin permissions

---

## Step 1 — Create the SharePoint Site

1. Go to **SharePoint Admin Centre → Sites → Create**
2. Choose **Team site**
3. Name: `Document Approvals`
4. Set privacy: Private
5. Add relevant members

---

## Step 2 — Create the Document Library

1. On the new site, click **New → Document Library**
2. Name: `Documents`
3. Click **Library Settings → Columns** and add each column from the table below

### Columns to Add

| Column Name | Type | Options / Notes |
|---|---|---|
| DocumentCategory | Choice | Policy; Procedure; Report; Contract; Template |
| SubmittedDate | Date and Time | Default = Today |
| ApprovalStatus | Choice | Draft; Pending; Approved; Rejected — Default = Draft |
| ApproverName | Person or Group | Single person |
| ApprovalDate | Date and Time | |
| RejectionComments | Multiple lines of text | Plain text |
| ReviewDeadline | Date and Time | |
| Version | Number | Default = 1 |

---

## Step 3 — Set Default Values

1. Go to **Library Settings → Column default value settings**
2. Set `ApprovalStatus` default = `Draft`
3. Set `SubmittedDate` default = `[Today]`

---

## Step 4 — Create a View

1. **Library Settings → Create View → Standard View**
2. Name: `Pending Approvals`
3. Filter: `ApprovalStatus is equal to Pending`
4. Sort: `SubmittedDate Ascending`

---

## Step 5 — Import the Power Automate Flow

1. Go to **power.microsoft.com**
2. Click **My Flows → Import → Import Package (Legacy)**
3. Upload `power-automate/approval-flow.json`
4. On the import screen, update connections:
   - SharePoint connection → select your M365 account
   - Office 365 Outlook → select your M365 account
5. Click **Import**

---

## Step 6 — Configure the Flow

1. Open the imported flow
2. Update `SiteAddress` to your SharePoint site URL
3. Update `ListName` to `Documents`
4. Update the approver email address in the **Start and wait for an approval** step
5. Save and **Turn on** the flow

---

## Step 7 — Test

1. Upload a test document to the library
2. Confirm `ApprovalStatus` changes to `Pending` automatically
3. Check the approver email arrives
4. Approve and verify status updates to `Approved`
5. Test rejection and verify comments are saved

---

## Permissions Matrix

| Role | Permission Level | What They Can Do |
|---|---|---|
| Document Owner | Contribute | Upload, edit own documents |
| Approver | Approve (custom) | Approve/reject, view all |
| Read Only | Read | View approved documents only |
| Admin | Full Control | All actions |

---

## Troubleshooting

**Flow not triggering?**
- Check the flow is turned on
- Confirm the trigger is set to the correct site and library
- Verify the condition checks `ApprovalStatus eq 'Draft'`

**Approval email not arriving?**
- Check the approver email in the flow
- Check spam/junk folder
- Verify Office 365 Outlook connection is authenticated
