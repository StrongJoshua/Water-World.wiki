Use Case: Unblock locked account
Primary Actor: Administrator (a high level account that can modify information the application stores at all levels)
Stakeholders: All non-administrator users of the application
Preconditions:  User account must be locked, application authentication prevents user from logging in, administrator must initiate unlocking action
Post conditions: User account is unlocked, user can login  
Main Success Scenario: 
1.	Administrator navigates to account management menu of application
2.	Administrator identifies user’s account from all accounts view and loads their information
3.	Administrator changes account status from locked to unlocked
4.	Administrator saves and updates account information in the application
5.	Login authentication will allow the previously locked account to login
Extensions:  
At Step 2: Administrator cannot find user
•	Display message indicating user cannot be found
•	Ask if administrator would like to create a new account or cancel
