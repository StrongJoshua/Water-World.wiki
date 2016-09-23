Use Case: Submit water report

Primary Actor: Authorized user (certified water reporter who has access to application)

Stakeholders: Water scarcity supervisors, people who use water sources, wildlife conservationists

Prereqs: User must be successfully logged on, user must have status that enables report creation

Postreqs: New water report is saved, historical log is updated, map is updated with latest information

Sunny Day (Main Success Scenario):
1) User chooses to create a new report (trigger event)
2) System displays a new report where the user can enter report information
3) User indicates when done editing new report
4) System checks that all necessary fields have been completed
5) System saves new report
6) System updates historical log to include newest report addition
7) System updates map to show newest report information

Extensions:
1) User does not have permission to create a new report
    1) Display message
    2) Allows user to request permission
    3) System returns to main screen
4) Not all necessary fields are filled
    1) Display warning message indicating what fields still need to be filled
    2) Keep current information and let user continue to edit report
    3) Try step 4 again once user resubmits