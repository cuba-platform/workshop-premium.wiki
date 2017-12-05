## Switch to IDE

Keep your application up and running and follow the steps:

1. Launch IntelliJ IDEA. The IDE should be up and running to enable [integration](https://doc.cuba-platform.com/manual-latest/ide_integration.html) with CUBA Studio
1. Go to Studio and click the **IDE** button in the **Project properties** section

The project will come up in the IDE.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/IDE_01.png)

## Project Structure

By default, any project consists of 4 [modules](https://doc.cuba-platform.com/manual-latest/app_modules.html): **global**, **core**, **web**, **gui**. The **global** module contains data model classes, **core** - middle tier services, **gui** - screens and components, **web** - web client-specific code.

You can have other clients in your projects, such as a desktop application or a web portal, which will be placed in separate modules.

The project root directory contains the application build scripts. Applications are [built](https://doc.cuba-platform.com/manual-latest/build.gradle.html) using Gradle.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/IDE_02.png)

# CUBA Studio IDE Integration

1. Go to the GENERIC UI section of the navigation panel in CUBA Studio
1. Select the `order-edit.xml` screen
1. Click the **IDE** button on top of the section

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/IDE_03.png)

IntelliJ IDEA will open the `order-edit.xml` file. We can edit any file of the project manually using IntelliJ IDEA (or your favourite IDE).

## Set Default Status for an Order

1. In your IDE, hold **Ctrl** button and click on `OrderEdit` in the class attribute of the XML descriptor to navigate to its implementation 
1. Override method [`initNewItem()`](https://doc.cuba-platform.com/manual-latest/abstractEditor.html#initNewItem)
1. Set status OrderStatus.NEW to the passed order

```java
public class OrderEdit extends AbstractEditor<Order> {

    @Override
    protected void initNewItem(Order item) {
        super.initNewItem(item);

        item.setStatus(OrderStatus.NEW);
    }
}
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/IDE_04.png)

# Hot Deploy

1. Open our application in the browser
1. Open/Reopen Application — Orders screen
1. Click **Create**
1. We see our changes, although we haven’t restarted the server
1. CUBA Studio automatically detects and hot-deploys changes, except for the data model, which saves a lot of time while UI development

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/IDE_05.png)

[next →](Services)