Often enterprise systems have more than one client. In our example, we have web client for our back office staff. In the future, we could come with an idea of having a mobile application for our customers. For this purpose, CUBA provides developers with the generic REST API.
REST API is enabled by default in the web client, thus we can use it right now for a simple web page that will show the list of recent orders for a logged in user.
Our page will consist of login form and list of recent orders.
1. Create orders.html and orders.js in the web module: /modules/web/web/VAADIN/orders.html
1. Add jquery-3.1.1.min.js and bootstrap.min.css prerequisites.

### REST API: orders.html

Let’s implement our page. Our HTML form will consist of 2 fields: login and password.  We will send login request to REST API on Submit button click:

### REST API: orders.js

We will send login request according to OAuth protocol:

### Add method to OrderService

We already have a calculateAmount method in OrderService, but it requires an Order instance as a parameter. 
As far as we will get only the order ID by the GET request, let’s create another calculateAmount implementation with UUID orderId as a parameter:
 
`BigDecimal calculateAmount(UUID orderId);`

### Implementation in OrderServiceBean

This newly created method will recover an order instance from its UUID and invoke the first calculateAmount method to return the BigDecimal value of the order amount. 

### Service Method Invocation (GET)

Before the execution with the REST API, a service method invocation must be allowed in the configuration file. Create the rest-services.xml file in the main package of the web module (e.g. com.company.workshop):

Then define the rest-services.xml file in the application properties file of the web module (web-app.properties):

### REST API: orders.js

Now we can come back to the orders.js file. So, if we are successfully logged in, then we load the list of recent orders.

1. Firstly, we invoke the calculateAmount method of the OrderService via the GET request with authentication parameters.
1. In case the data retrieved, we append a new table row to the ordersList table: the order description and the order amount, calculated on the server side.

### REST API: result

And if we try to log in using default login: admin and password: admin, we will see our orders list: