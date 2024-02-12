Feature Overview:
The OpsUi application must support a Permissions view that allows supervisors to manage user permissions effectively. This feature is accessible through the Administrator > Permissions menu after a supervisor has logged into the application.

{
  "_id": ObjectId("5f47a7b6e147b96d9ec953bf"),
  "supervisorId": "supervisor123",
  "applicationName": "HR Management System",
  "action": {
    "type": "Permission Updated",
    "details": {
      "permissionName": "View Salary Details",
      "changedFrom": "Read-Only",
      "changedTo": "Read-Write"
    }
  },
  "userIdAffected": "employee456",
  "timestamp": ISODate("2024-02-12T10:00:00Z")
}
