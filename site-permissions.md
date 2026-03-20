{
  "name": "Document Approval Workflow",
  "description": "Automates document approval in SharePoint with email notifications and status tracking",
  "trigger": {
    "type": "SharePoint_ItemCreatedOrModified",
    "inputs": {
      "siteAddress": "https://yourorg.sharepoint.com/sites/documents",
      "listName": "Documents",
      "triggerCondition": "ApprovalStatus eq 'Draft'"
    }
  },
  "actions": [
    {
      "step": 1,
      "name": "Set_Status_Pending",
      "type": "SharePoint_UpdateItem",
      "inputs": {
        "siteAddress": "@trigger.siteAddress",
        "listName": "Documents",
        "id": "@triggerBody()?['ID']",
        "ApprovalStatus": "Pending",
        "SubmittedDate": "@utcNow()"
      }
    },
    {
      "step": 2,
      "name": "Notify_Submitter_Received",
      "type": "SendEmail",
      "inputs": {
        "to": "@triggerBody()?['SubmittedBy']?['Email']",
        "subject": "Document Submitted for Approval – @{triggerBody()?['Title']}",
        "body": "Your document has been submitted for approval and is awaiting review."
      }
    },
    {
      "step": 3,
      "name": "Start_Approval",
      "type": "Approvals_CreateAndWait",
      "inputs": {
        "approvalType": "FirstToRespond",
        "title": "Approval Required: @{triggerBody()?['Title']}",
        "assignedTo": "@triggerBody()?['ApproverName']?['Email']",
        "details": "Document: @{triggerBody()?['Title']}\nCategory: @{triggerBody()?['DocumentCategory']}\nSubmitted By: @{triggerBody()?['SubmittedBy']?['DisplayName']}\nDocument Link: @{triggerBody()?['_dlc_DocIdUrl']?['Url']}"
      }
    },
    {
      "step": 4,
      "name": "Condition_Approved",
      "type": "Condition",
      "expression": "@equals(outputs('Start_Approval')?['body/outcome'], 'Approve')",
      "trueActions": [
        {
          "name": "Update_Status_Approved",
          "type": "SharePoint_UpdateItem",
          "inputs": {
            "ApprovalStatus": "Approved",
            "ApprovalDate": "@utcNow()"
          }
        },
        {
          "name": "Email_Approved",
          "type": "SendEmail",
          "inputs": {
            "subject": "✅ Document Approved – @{triggerBody()?['Title']}",
            "body": "Your document has been approved by @{outputs('Start_Approval')?['body/approver']} on @{formatDateTime(utcNow(), 'dd/MM/yyyy')}."
          }
        }
      ],
      "falseActions": [
        {
          "name": "Update_Status_Rejected",
          "type": "SharePoint_UpdateItem",
          "inputs": {
            "ApprovalStatus": "Rejected",
            "ApprovalDate": "@utcNow()",
            "RejectionComments": "@outputs('Start_Approval')?['body/comments']"
          }
        },
        {
          "name": "Email_Rejected",
          "type": "SendEmail",
          "inputs": {
            "subject": "❌ Document Requires Revision – @{triggerBody()?['Title']}",
            "body": "Your document requires revision.\nComments: @{outputs('Start_Approval')?['body/comments']}\n\nPlease review and resubmit."
          }
        }
      ]
    }
  ]
}
