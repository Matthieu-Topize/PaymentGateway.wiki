Welcome to the PaymentGateway wiki!

## Connecting the database.
#1 Right click on the database project in solution explorer.\
![image](https://user-images.githubusercontent.com/26946187/61613759-3b712c80-ac73-11e9-8dda-ada9dae235dd.png)\
#2 Select publish.\
#3 Click on edit.\
![image](https://user-images.githubusercontent.com/26946187/61613951-a02c8700-ac73-11e9-8a1f-757059bc6c8e.png)\
#4 Click Browse > MSSQLLocalDB > OK\
![image](https://user-images.githubusercontent.com/26946187/61614066-e2ee5f00-ac73-11e9-8f60-941dbabeb9ed.png)\
#5 Enter PaymentDB as name\
![image](https://user-images.githubusercontent.com/26946187/61614158-17fab180-ac74-11e9-89a3-7e8cd2066413.png)\
#6 Click on publish

## Making a payment.
#1 Run the project by clicking on IIS Express
![image](https://user-images.githubusercontent.com/26946187/61583504-d968d800-ab49-11e9-9030-83d4fa03cde5.png)\
#2 Download and run postman for windows.\
#3 Select POST , then enter the link :
http://localhost:6600/api/payments \
#4 Input the following parameters\
![image](https://user-images.githubusercontent.com/26946187/61583530-28af0880-ab4a-11e9-99f8-ed25c0f7bedb.png)
#5 Click on send and the result will appear in the body part.\
![image](https://user-images.githubusercontent.com/26946187/61583533-657aff80-ab4a-11e9-90a4-fc8da749b54b.png)
#6 A status and a reference will be returned.

**Mocking the bank**\
**Note**: If amount is greater or equal to 500 and cardNumber is equal to "5555555555554444" then a successful request will be returned.Else a bad request will be returned.
***

## Retrieving a payment.
#1 Select GET and then enter the link :
http://localhost:6600/api/payments \
#2 Select reference as the only parameter and input the reference value which was return when making a payment.
![image](https://user-images.githubusercontent.com/26946187/61583626-b17a7400-ab4b-11e9-958f-64c588c83918.png)\
#3 Click send\
#4 The result of the query will appear in the body part.
![image](https://user-images.githubusercontent.com/26946187/61583570-1386a980-ab4b-11e9-959d-27834dc91ed4.png)

## Assumptions
1.This project uses a local sql db.Instead entity framework could be use since It eliminates the need for most of the data-access code that developers usually need to write.\
2.Instead of mocking the bank part , can use a real bank api but it will be very difficult.\
3.Since only payment gateway had to be implemented , no user interfaces were created , rather the solution runs directly on IIS Express.\
4.Can implement the front side of the project (e.g e-commerce website) and use that to detect flaws in the payment gateway.\
5.Since project runs on IIS Express , implementation of application metrics , pipeline , application logging , etc is not possible in this case.
