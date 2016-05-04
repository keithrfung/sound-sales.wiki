###Description

A user will login as a accountant and edit a region with a mistaken name.

> User Story 8: As Accounting, I want to update a sales region so I can change region details

### Procedure

**PreCondition -** (1) Tester must be logged out. 

1. Navigate to **[Sound Sales Site](https://sound-sales.herokuapp.com)**
2. Login as Accounting using email: 'annie@sales.com' & password: 'password'
3. Select **Regions** Drop-Down
3. Select **View Regions**
4. Select **Edit** on any region marked as 'Mistake'; Example 'Mistake1'
5. Replace 'Mistake' in Name to 'Area'; Example: 'Mistake1' = 'Area1'
6. Click 'Save'

[[images/EditRegion_test.PNG]]

**Post Condition -** *See Expected Result*

###Expected Result
Region should be modified. There will be a confirmation and page to display the region. The information should match your input. 

[[images/EditRegion_test1.PNG]]