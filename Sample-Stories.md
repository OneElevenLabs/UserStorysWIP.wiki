User Stories for HR Policy Bot - Leave Balance Inquiry
As an employee, I want to be able to ask the bot for my current leave balance, so that I can quickly know how many leave days I have left.

Acceptance Criteria:
When I ask the bot for my leave balance, it should respond with the correct number of leave days I have available, based on the data from Workday.
As an employee, I want the bot to understand variations of how I ask for my leave balance, so that I can get the information even if I phrase my question differently.

Acceptance Criteria:
The bot should be able to respond to different queries like "How much leave do I have left?", "What's my PTO balance?", "Check my vacation days", etc., and still provide the correct leave balance.
As an employee, I want the bot to inform me of any pending leave requests that might impact my available leave balance, so that I am aware of my total upcoming leaves.

Acceptance Criteria:
The bot should notify me of any approved, pending, or scheduled leave that has not yet been deducted from my balance, showing both the current balance and the upcoming deduction.
As an employee, I want to be able to ask the bot for a summary of my leave transactions (e.g., recent leave taken, upcoming leaves), so that I can keep track of my leave history.

Acceptance Criteria:
When I ask the bot for my leave summary, it should provide details of recent leave taken, upcoming approved leaves, and any pending requests.
As an employee, I want the bot to notify me if there is any discrepancy between the leave balance it provides and what is shown in Workday, so that I can address any issues with HR.

Acceptance Criteria:
If there is a mismatch between the bot’s data and Workday’s data, the bot should alert me and suggest contacting HR for clarification.
As an employee, I want the bot to integrate seamlessly with Workday so that the leave balance data it provides is always up-to-date.

Acceptance Criteria:
The bot should fetch real-time leave balance data from Workday each time a query is made, ensuring the information is accurate.
As an HR administrator, I want to be able to configure the bot to provide additional information related to leave policies, so that employees are informed about relevant rules (e.g., carryover limits, accrual rates).

Acceptance Criteria:
The bot should provide an optional section with leave policy information whenever an employee asks for their balance, and HR should be able to update this content as needed.
As an employee, I want the bot to allow me to request leave directly after checking my leave balance, so that I can conveniently plan my time off.

Acceptance Criteria:
After the bot provides my leave balance, it should offer an option to initiate a leave request, linking directly to the Workday leave request form.
As an HR administrator, I want to be able to access logs of bot interactions, so that I can monitor usage and address any recurring issues or questions from employees.

Acceptance Criteria:
The bot should record and store logs of all interactions, including employee queries and the bot’s responses, accessible through an admin dashboard.
As an employee, I want to receive a confirmation message from the bot after it retrieves my leave balance, so that I am assured the information is accurate and up-to-date.

Acceptance Criteria:
After displaying the leave balance, the bot should show a confirmation message stating that the information is retrieved from Workday and is current as of the time of the query.
