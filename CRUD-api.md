### Introduction:
Created a new CRUD API for Customers data.
### Objective:
Created a new CRUD API for Customers data with some fields like customer_id, customer_name and customer_email. Created JS and JSON files for adding a new customer, listing all the customers, updating a customer and deleting a customer, performed the exercise using Yargs Module.
Input:
List, Add, Delete and Update commands.
Output:
Performs listing up the customers, addition of customers, deletion of customers, updating the details of customers.

### Implementation:

### App.js
Below code is for the declaration, used require() function to include the modules, We used yargs which helps to build interactive command line tools by parsing arguments and generating an elegant user interface. fs, yargs are for creating a note app to perform CRUD.
We have declared Id, Name, Email
 

![image](https://user-images.githubusercontent.com/60243183/76137690-c7bb3e80-600d-11ea-8960-a72333829a69.png)

In the below code we declared commands for add, list, remove and update.
We used ---var command = yargs.argv._[0]; ----to read from command line. 
 
![image](https://user-images.githubusercontent.com/60243183/76137705-e8839400-600d-11ea-92ba-7b6517446663.png)

In the below code If else function is used to add a new customer and list, read, update and delete  the customers
 

![image](https://user-images.githubusercontent.com/60243183/76137707-f2a59280-600d-11ea-983d-e9e66de743a6.png)
 

### Customer-data.json
Below Json file is used to store the customer details like customer id, customer email, customer name.
 
![image](https://user-images.githubusercontent.com/60243183/76137708-f89b7380-600d-11ea-9728-926d48020bd7.png)

### Customer.js
In the below code we used fetchCustomers which servs as a utility function. 

![image](https://user-images.githubusercontent.com/60243183/76137712-fd602780-600d-11ea-
9fa6-c41afa115c67.png)

Wrote data into Json.
Added new customer.
We have used utility function to add/remove customer data.
 
![image](https://user-images.githubusercontent.com/60243183/76137718-081abc80-600e-11ea-8b91-c9d220cc9ffe.png)



### Output:

### List
![image](https://user-images.githubusercontent.com/60243183/76137723-110b8e00-600e-11ea-88c0-559c58cbd3f4.png)
### Add
![image](https://user-images.githubusercontent.com/60243183/76137726-1963c900-600e-11ea-8e85-df826a27f2bc.png)

### List of all customers including added customer
###  
![image](https://user-images.githubusercontent.com/60243183/76137731-208ad700-600e-11ea-85fc-64d9afc28b08.png)

### Removing user 3
###  
![image](https://user-images.githubusercontent.com/60243183/76137734-27b1e500-600e-11ea-8863-019d5bef08d1.png)

### Updating user 1

![image](https://user-images.githubusercontent.com/60243183/76137737-2da7c600-600e-11ea-9c5a-4b819f4029ff.png)
















 

