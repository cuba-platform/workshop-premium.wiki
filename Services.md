As the next step, let’s add business logic to our system to calculate the order price when we save it in the edit screen. The amount will be based on the spare parts price and time spent by the mechanic.
To use mechanic hourly rate, we’ll need to load this attribute, so we need to add it to order-view.

1. Switch to Studio
1. Open the DATA MODEL section of Studio navigation panel
1. Edit order-view
1. Include the hourlyRate attribute to the view
1. Click OK to save the view

## Generate Service stub

Business logic changes can happen very often, so it would be better to put it in a separate class - a service that different system parts will be able to invoke to calculate the price for repair. Let’s create a stub for such service from Studio and implement the price calculation logic there. And on our screen, we’ll create the method to invoke this service.

1. Go to the MIDDLEWARE section in Studio
1. Click New -> Service
1. Change the last part of Interface name to OrderService

## Service interface and bean generation

In the Interface tab, we can see the source code of the service interface, the Bean tab shows its implementation. The interface will be located in the global module, its implementation - in the core module. 
The service will be available for invocation for all clients that are connected to the middle tier of our application (web-client, portal, mobile clients or integration with third-party applications).

## Add method to a service

1. Click Apply to save interface stub
1. Select the OrderService item in the Interface field
1. Click IDE
1. In IntelliJ DEA, we’ll see the service interface, let’s add the amount calculation method to it BigDecimal calculateAmount(Order order)

## Service method implementation

1. Go to OrderServiceBean using the green navigation icon at the left
1. Implement the method

## Call the service method from UI

1. Go to the screen controller of the Order editor (OrderEdit class)
1. Add OrderService field to class and annotate it with @Inject annotation
1. Override the preCommit() method and invoke the calculation method of OrderService

## Test the service call

1. Restart your application using the Run — Restart application action from Studio
1. Open Application — Orders from the menu
1. Open editor screen for any order
1. Set Hours Spent
1. Click OK to save order
We can see a newly calculated value of the amount in the table