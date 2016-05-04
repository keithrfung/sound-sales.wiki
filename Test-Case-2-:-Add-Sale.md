###Description

A user will login as a sales persona and add a sale.

> User Story 14: As a Sales Person, I want to add a new sale so I can get commission

### Procedure

**PreCondition -** (1) Tester must be logged out. 

1. Navigate to **[Sound Sales Site](https://sound-sales.herokuapp.com)**
2. Login as Sales using email: 'sam@sales.com' & password: 'password'
3. Select **Sales** Drop-Down
4. Select **Add Sale**
5. Select **Salesperson** of 'Sam Salesperson'
6. Select **Client** of 'Allied Corporation'
7. Select **Product** of 'Microsoft Word 2016'
8. Enter **Quantity** as 5;
9. Enter **Tax** as 5% ;
10. Select **Payment Type** of 'Credit Card'
10. Set **Sales Date** to current date and time
11. Click **Save**


[[images/AddSale_test.PNG || alt=AddSale_test]]
![](images/AddSale_test.png)

**Post Condition -** *See Expected Result*

###Expected Result
Sale should be added. There will be a confirmation and page to display the sale. The information should match your input.
Subtotal should be: $500.00
Total should be: $525.00
 
[[images/AddSale_test1.PNG || alt=AddSale_test1]]