Often enterprise systems have more than one client. In our example, we have web client for our back office staff. In the future, we could come with an idea of having a mobile application for our customers. For this purpose, CUBA provides developers with the [generic REST API](https://doc.cuba-platform.com/manual-latest/rest_api_v2.html).

REST API is enabled by default in the web client, thus we can use it right now for a simple web page that will show the list of recent orders for a logged in user.

Our page will consist of login form and list of recent orders.

1. Create `orders.html` and `orders.js` in the web module: `/modules/web/web/VAADIN/orders.html`
1. Add `jquery-3.1.1.min.js` and `bootstrap.min.css` prerequisites.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/RA_01.png)

### REST API: orders.html

Let’s implement our page. Our HTML form will consist of 2 fields: login and password.  We will send the login request to REST API on Submit button click:

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/RA_02.png)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <script type="text/javascript" src="jquery-3.1.1.min.js"></script>
    <link rel="stylesheet" href="bootstrap.min.css"/>
    <script type="text/javascript" src="orders.js"></script>
</head>
<body>
<div style="width: 300px; margin: auto;">
    <h1>Bike Workshop</h1>

    <div id="loggedInStatus" style="display: none" class="alert alert-success">
        Logged in successfully
    </div>
    <div id="loginForm">
        <div class="form-group">
            <label for="loginField">Login:</label>
            <input type="text" class="form-control" id="loginField">
        </div>
        <div class="form-group">
            <label for="passwordField">Password:</label>
            <input type="password" class="form-control" id="passwordField">
        </div>
        <button type="submit" class="btn btn-default" onclick="login()">Submit</button>
    </div>

    <div id="recentOrders" style="display: none">
        <h2>Orders</h2>
        <table id="ordersList" width="300">
            <tr>
                <th>Description</th>
                <th>Amount</th>
            </tr>
        </table>
    </div>
</div>
</body>
</html>
```

### REST API: orders.js

We will send login request according to OAuth protocol:

```js
var oauthToken = null;

function login() {
    var userLogin = $('#loginField').val();
    var userPassword = $('#passwordField').val();
    $.post({
        url: 'http://localhost:8080/app/rest/v2/oauth/token',
        headers: {
            'Authorization': 'Basic Y2xpZW50OnNlY3JldA==',
            'Content-Type': 'application/x-www-form-urlencoded'
        },
        dataType: 'json',
        data: {grant_type: 'password', username: userLogin, password: userPassword},
        success: function (data) {
            oauthToken = data.access_token;
            $('#loggedInStatus').show();
            $('#loginForm').hide();
            loadRecentOrders();
        }
    })
}
```

### Add Method to OrderService

We already have a `calculateAmount()` method in `OrderService`, but it requires an Order instance as a parameter. 
As far as we will get only the order ID by the GET request, let’s create another `calculateAmount()` implementation with `UUID orderId` as a parameter:
 
```java
public interface OrderService {
    String NAME = "workshop_OrderService";

    BigDecimal calculateAmount(Order order);

    BigDecimal calculateAmount(UUID orderId);
}
```

### Implementation in OrderServiceBean

This newly created method will recover an order instance from its UUID and invoke the first `calculateAmount()` method to return the BigDecimal value of the order amount:

```java
@Override
public BigDecimal calculateAmount(UUID orderId){
    LoadContext<Order> context=LoadContext.create(Order.class)
            .setQuery(LoadContext.createQuery("select o from workshop$Order o where o.id = :orderId")
                    .setParameter("orderId",orderId)).setView("order-view");
    Order order=dataManager.load(context);
    return calculateAmount(order);
}
```

### Service Method Invocation (GET)

Before being executed with the REST API, a [service method invocation](https://doc.cuba-platform.com/manual-latest/rest_api_v2_ex_service_get.html) must be allowed in the configuration file. Create the `rest-services.xml` file in the main package of the **web** module (e.g. `com.company.workshop`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<services xmlns="http://schemas.haulmont.com/cuba/rest-services-v2.xsd">
    <service name="workshop_OrderService">
        <method name="calculateAmount">
            <param name="orderId" type="java.util.UUID"/>
        </method>
    </service>
</services>
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/RA_03.png)

Then define the `rest-services.xml` file in the application properties file of the web module (**web-app.properties**):

```
cuba.rest.servicesConfig = +com/company/workshop/rest-services.xml 
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/RA_04.png)

### REST API: orders.js

Now we can come back to the `orders.js` file. So, if we are successfully logged in, then we load the list of recent orders.

1. Firstly, we invoke the calculateAmount method of the `OrderService` via the GET request with authentication parameters.
1. In case the data retrieved, we append a new table row to the `ordersList` table: the order description and the order amount, calculated on the server side.

```js
function loadRecentOrders() {
    $.get({
    url: 'http://localhost:8080/app/rest/v2/entities/workshop$Order?view=_local',
    headers: {
        'Authorization': 'Bearer ' + oauthToken,
        'Content-Type': 'application/x-www-form-urlencoded'
    },
    success: function (data) {
        $('#recentOrders').show();
        $.each(data, function (i, order) {
            $.get({
                url: 'http://localhost:8080/app/rest/v2/services/workshop_OrderService/' +
	                    'calculateAmount?orderId='.concat(order.id),
                headers: {
                    'Authorization': 'Bearer ' + oauthToken,
                    'Content-Type': 'application/x-www-form-urlencoded'
                    },
                success: function (data) {
                    $('#ordersList').append("<tr>" + "<td>" + order.description + "</td>" +
                    "<td>" + data + "</td>" + "</tr>");
                    }
                })
            });
        }
    });
}
```

### REST API: Result

And if we try to log in using default _login: admin_ and _password: admin_, we will see our orders list:

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/RA_05.png)

[finish →](Summary)