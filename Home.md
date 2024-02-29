Title: Manage Permissions and View Entitlements for a Subordinate User

As a Supervisor,
I want to be able to view entitlements for a subordinate user and modify their permissions,
So that I can manage their access efficiently and effectively.

Acceptance Criteria:
1. When the Supervisor selects a subordinate user from the list on the Permissions page:
    a. The page updates to display the selected user's permissions grouped by applications.
    b. The page also displays a list of entitlements for the selected user, similar to the data presented on the welcome page for the logged-in user.
2. The Supervisor can add or remove permissions for the selected user by checking or unchecking their value.
3. The Supervisor can select multiple permissions to modify.
4. When the Supervisor selects the "Save" button:
    a. A modal will appear listing the updates made.
    b. The Supervisor can confirm or cancel their permissions update request.
5. If the Supervisor selects "Confirm":
    a. A loading icon will appear.




[
  {
    "_id": ObjectId("..."),
    "userID": "User ID 1",
    "applicationPermissions": [
      {
        "application": {
          "_id": ObjectId("..."),
          "name": "Application 1",
          "type": "Type A",
          "description": "Description of Application 1",
          "addedBy": "User A"
        }
      },
      // More application permissions for User ID 1...
    ]
  },
  {
    "_id": ObjectId("..."),
    "userID": "User ID 2",
    "applicationPermissions": [
      {
        "application": {
          "_id": ObjectId("..."),
          "name": "Application 2",
          "type": "Type B",
          "description": "Description of Application 2",
          "addedBy": "User B"
        }
      },
      // More application permissions for User ID 2...
    ]
  },
  // More permission documents...
]

    b. A success or failure message will appear upon completion of the update process.
6. The Supervisor can only view entitlements for the selected user; no modifications to entitlements are allowed.


Description:
This feature enables Supervisors to manage permissions and view entitlements for a selected subordinate user. On the Permissions page, Supervisors can modify permissions by adding or removing them for the chosen user. A list of entitlements for the user is displayed for reference. Upon saving changes, a confirmation modal appears, followed by a success or failure message. 
