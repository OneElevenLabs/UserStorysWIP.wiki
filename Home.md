User Story: Update Detail Screen Design for Threshold Data
As an Ops UI Architect,
I want to update the design of the details screen for threshold data,
So that users can view all attributes, audit details, and see which controls are using specific thresholds efficiently.

Acceptance Criteria:

The details screen displays all attributes of the threshold comprehensively.
Audit details are accessible and clearly presented on the details screen.
The screen shows which controls are utilizing the threshold, aiding in traceability and management.
Users can query thresholds by scope, including the legal entity vehicle, enhancing searchability and relevance.
The updated design is approved by the Ops UIS Architects.
Tasks:

Conduct a requirements gathering session to ensure all necessary attributes and audit details are included.
Redesign the details screen to incorporate all required information, including a section that lists controls associated with the threshold.
Implement query functionality that allows filtering by scope and legal entity vehicle.
Develop and refine wireframes for the redesigned details screen.
Present the wireframes for feedback and obtain approval from the Ops UIS Architects.
This user story focuses on the enhancements needed for the details screen, ensuring that it not only meets the functional requirements but also improves user interaction and efficiency. By clearly listing the attributes, audit details, and related controls, along with advanced query options, the screen will serve as a comprehensive tool for users to manage threshold data effectively.


Title: Implementation of New Threshold Roles

As a system administrator,

I want to be able to create and assign three new roles—THRESHOLD_MAKER, THRESHOLD_CHECKER, and THRESHOLD_VIEWER—in our system,

So that users can have clearly defined permissions that align with their responsibilities regarding threshold management.

Acceptance Criteria:

Role Creation:
The system should allow the creation of three distinct roles: THRESHOLD_MAKER, THRESHOLD_CHECKER, and THRESHOLD_VIEWER.
Each role should have specific permissions and limitations which prevent them from performing functions outside their scope.
Role Assignment:
System administrators should be able to assign and reassign these roles to users through a user-friendly interface.
Administrators can view a list of all users with their respective roles.
Permissions for Each Role:
THRESHOLD_MAKER: Can create and modify thresholds but cannot approve them.
THRESHOLD_CHECKER: Can review and approve or reject thresholds created by the THRESHOLD_MAKER. Cannot create or modify thresholds.
THRESHOLD_VIEWER: Can only view thresholds and related statistics; cannot create, modify, or approve thresholds.