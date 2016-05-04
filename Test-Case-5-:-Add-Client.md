###Description

A user will login as an accountant and add a client.

> User Story 5: As Accountant, I want to add a new client so I can keep track of clients

### Procedure

**PreCondition -** (1) Tester must be logged out. 

1. Navigate to **[Sound Sales Site](https://sound-sales.herokuapp.com)**
2. Login as Accounting using email: 'annie@sales.com' & password: 'password'
3. Select **Clients** Drop-Down
4. Select **Add Client**
5. Enter **Name** as 'Company'
5. Enter **Phone** as '0123456789'
5. Enter **Address Line 1** as '8000 York Road'
5. Skip **Address Line 2**  
5. Enter **City** as 'Towson'
5. Enter **State** as 'MD'
5. Enter **Zipcode** as '21252'
5. Enter **Country** as 'United State'
9. Click **Save**

[[images/AddCustomer_test.PNG]]

**Post Condition -** *See Expected Result*

###Expected Result
Client should be added. There will be a confirmation and page to display the client. The information should match your input. 

[[images/AddCustomer_test1.PNG]]