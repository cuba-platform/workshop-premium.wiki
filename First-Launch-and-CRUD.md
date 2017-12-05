# Login Screen

The system [login screen](https://doc.cuba-platform.com/manual-latest/login_screen.html) has appeared. This is a standard CUBA screen, which can be customized, as everything in CUBA, to meet specific requirements.

1. Click **Submit** to login

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_01.png)

### Orders Browser

Since we have not changed the application [menu](https://doc.cuba-platform.com/manual-latest/menu.xml.html), our items are displayed by default under the Application menu.

1. Open Application — Orders from the menu

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_02.png)

This is a standard browser screen with a filter on top and a table below.

### Order Editor

1. Click **Create** and enter the description
1. Select Status: New
1. Click button […] to select a client for the order

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_03.png)

## Clients Browser

So far we don’t have any clients. Let's create one.

1. Click **Create**
1. Fill attributes of the new client
    * Name: Alex
    * Phone number: 999-99-99
    * Email: alex@test.com
1. Click **OK**
1. Click **Select** to set client to the order

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_04.png)

## Assign Mechanic for the Order

You are now back to the Order editor screen

1. Click button […] at the right of the mechanic field in the Order editor
1. Click Create to add a new mechanic
1. Select admin user for this mechanic
1. Enter hourly rate
1. Click **OK**
1. Select mechanic for the order

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_05.png)

You can go back to any of opened screens using the navigation at the top of the screen.

### CRUD Application

1. Fulfil some description and set the New status 
1. Click **OK** to save the order

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/FL_06.png)

This is a small working CRUD application that writes data to the database and allows you to simply keep track of orders.

We can search for orders using our Filter.
Table component enables us to hide and change the width of columns. Also, our table is sortable.

[next →](Generic-Filter) 