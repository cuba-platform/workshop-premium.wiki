# Login screen

The system login screen has appeared. This is a standard CUBA screen, which can be customized, as everything in CUBA, to meet specific requirements.

1. Click Submit to login

### Orders browser
Since we have not changed the application menu, our items are displayed by default under the Application menu.

1. Open Application — Orders from the menu

This is a standard browser screen with a filter on top and a table below.

### Order editor
1. Click Create and enter the description
1. Select Status: New
1. Click button […] to select a client for the order

## Clients browser
So far we don’t have any clients. Let's create one.
1. Click Create
1. Fill attributes of the new client
    * Name: Alex
    * Phone number: 999-99-99
    * Email: alex@test.com
1. Click OK
1. Click Select to set client to the order

## Assign mechanic for the order
You are now back to the Order editor screen
1. Click button […] at the right of the mechanic field in the Order editor
1. Click Create to add a new mechanic
1. Select admin user for this mechanic
1. Enter hourly rate
1. Click OK
1. Select mechanic for the order

You can go back to any of opened screens using the navigation at the top of the screen.


### CRUD application
1. Fulfil some description and set the New status 
1. Click OK to save the order

This is a small working CRUD application that writes data to the database and allows you to simply keep track of orders.

We can search for orders using our Filter.
Table component enables us to hide and change the width of columns. Also, our table is sortable.


