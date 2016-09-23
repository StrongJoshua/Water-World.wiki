# View available water sources
* Primary actor: User

* Prereqs: User is logged in
* Postreqs: Available water sources loaded and displayed to user

## Main success scenario:

1) User selects "Display water sources" control

2) System displays Google map with water source pins overlay

## Extensions:

2a) Retrieving water sources or map fails (Network Exception)

* Display "Network error" message
* Return to user login screen