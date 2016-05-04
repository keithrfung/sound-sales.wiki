###Description

A user will login to Harry HumanResources and add a user to the system. 

> User Story 1: As Human Resources, I want to add new users so that users can complete their tasks

### Procedure

**PreCondition -** (1) Tester must be logged out. (2) User with your unique email does not exist in system. If so, delete user.

1. Navigate to **[Sound Sales Site](https://sound-sales.herokuapp.com)**
2. Login as Human Resources using email: 'harry@sales.com' & password: 'password'
3. Select **Users** Drop-Down
4. Select **Add User**
5. Enter **First Name** as your first name; Example: 'John'
6. Enter **Last Name** as your last name; Example: 'Smith'
7. Enter **Email** as first initial and last name at sales.com; Example: 'jsmith@sales.com'
8. Enter **Password** & **Password Confirmation** as 'password'
9. Select **Role** of 'Sales'
10. Select **Region** of 'East'
11. Click **Save**

**FIXME INSERT IMAGE**
[[images/AddUser_test.PNG || alt=AddUser_test]]
![](images/AddUser_test.png)
**Post Condition -** *See Expected Result*

###Expected Result
User should be added. There will be a confirmation and page to display the user. The information should match your input. 

**FIXME INSERT IMAGE**