As the next step, let’s add [business logic](https://doc.cuba-platform.com/manual-latest/business_logic_recipes.html) to our system to calculate the order price when we save it in the edit screen. The amount will be based on the spare parts price and time spent by the mechanic.
To use mechanic hourly rate, we’ll need to load this attribute, so we need to add it to `order-view`.

1. Switch to Studio
1. Open the DATA MODEL section of Studio navigation panel
1. Edit `order-view`
1. Include the `hourlyRate` attribute to the view
1. Click **OK** to save the view

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_01.png)

## Generate Service Stub

Business logic changes can happen very often, so it would be better to put it in a separate class - a [service](https://doc.cuba-platform.com/manual-latest/using_services_recipe.html) that different system parts will be able to invoke to calculate the price for repair. Let’s [create a stub](https://doc.cuba-platform.com/manual-latest/service_creation.html) for such service from Studio and implement the price calculation logic there. And on our screen, we’ll create the method to invoke this service.

1. Go to the MIDDLEWARE section in Studio
1. Click **New -> Service**
1. Change the last part of Interface name to `OrderService`

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_02.png)

## Service Interface and Bean Generation

In the INTERFACE tab, we can see the source code of the service interface, the BEAN tab shows its implementation. The interface will be located in the **global** module, its implementation - in the **core** module. 
The service will be available for invocation for all clients that are connected to the [middle tier](https://doc.cuba-platform.com/manual-latest/middleware.html) of our application (web-client, portal, mobile clients or integration with third-party applications).

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_03.png)

## Add Method to a Service

1. Click **Apply** to save interface stub
1. Select the `OrderService` item in the **Interface** field
1. Click **IDE**
1. In IntelliJ DEA, we’ll see the service interface, let’s add the amount calculation method to it `BigDecimal calculateAmount(Order order)`:

```java
package com.company.workshop.service;

import com.company.workshop.entity.Order;
import java.math.BigDecimal;
import java.util.UUID;

public interface OrderService {
    String NAME = "workshop_OrderService";

    BigDecimal calculateAmount(Order order);
}
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_04.png)

## Service Method Implementation

1. Go to `OrderServiceBean` using the green navigation icon at the left
1. Implement the method:

```java
package com.company.workshop.service;

import com.company.workshop.entity.Order;
import com.company.workshop.entity.SparePart;
import org.springframework.stereotype.Service;
import javax.inject.Inject;
import java.math.BigDecimal;

@Service(OrderService.NAME)
public class OrderServiceBean implements OrderService {

    @Inject
    private DataManager dataManager;

    @Override
    public BigDecimal calculateAmount(Order order) {
        BigDecimal amount = new BigDecimal(0);
        if (order.getHoursSpent() != null) {
            amount = amount.add(new BigDecimal(order.getHoursSpent())
                    .multiply(order.getMechanic().getHourlyRate()));
        }
        if (order.getParts() != null) {
            for (SparePart part : order.getParts()) {
                amount = amount.add(part.getPrice());
            }
        }
        return amount;
    }
}
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_05.png)

## Call the Service Method from UI

1. Go to the screen controller of the Order editor (`OrderEdit` class)
1. Add `OrderService` field to class and annotate it with `@Inject` annotation
1. Override the `preCommit()` method and invoke the calculation method of `OrderService`

```java
public class OrderEdit extends AbstractEditor<Order> {

    @Inject
    private OrderService orderService;

    @Override
    protected void initNewItem(Order item) {...}

    @Override
    protected boolean preCommit() {
        Order order = getItem();

        order.setAmount(orderService.calculateAmount(order));

        return super.preCommit();
    }
}
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_06.png)

## Test the Service Call

1. Restart your application using the **Run —> Restart application server** action from Studio
1. Open Application — Orders from the menu
1. Open editor screen for any order
1. Set Hours Spent
1. Click **OK** to save order

We can see a newly calculated value of the amount in the table:

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/S_07.png)

[next →](Charts) 