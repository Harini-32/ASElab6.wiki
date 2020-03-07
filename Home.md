# Advanced software Engineering LAB-6 Report
________________________________________

### Team Details:
Team Id: 6_1
### Team members:
1.	Harini Reddy Anumandla
Contribution: 50%
2.	Pooja Reddy Gopu
Contribution: 50%

### Introduction:
Created a new CRUD API for Customers data.
### Objective:
Created a new CRUD API for Customers data with some fields like customer_id, customer_name and customer_email. Created JS and JSON files for adding a new customer, listing all the customers, updating a customer and deleting a customer, performed the exercise using Yargs Module.
Input:
List, Add, Delete and Update commands.
Output:
Performs listing up the customers, addition of customers, deletion of customers, updating the details of customers.








Code Explanation:
App.js
Below code is for the declaration, used require() function to include the modules, We used yargs which helps to build interactive command line tools by parsing arguments and generating an elegant user interface. fs, yargs are for creating a note app to perform CRUD.
We have declared Id, Name, Email
 












In the below code we declared commands for add, list, remove and update.
We used ---var command = yargs.argv._[0]; ----to read from command line. 
 
In the below code If else function is used to add a new customer and list, read, update and delete  the customers
 

 

Customer-data.json
Below Json file is used to store the customer details like customer id, customer email, customer name.
 

Customer.js
In the below code we used fetchCustomers which servs as a utility function. 
Wrote data into Json.
Added new customer.
We have used utility function to add/remove customer data.
 

Output:

List
 
Add
 
List of all customers including added customer
 

Removing user 3
 
Updating user 1
 

