# Screens Scaffolding

## Screens for SpareParts

Let’s create the standard browser and editor for the `SparePart` entity.

1. Select `SparePart` on the DATA MODEL section
1. Click **New -> Generic UI screen**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_01.png)

On this screen, we can specify the type of the screen, where to place the screens, which menu item will be used to open the browser screen.
The following terminology is used:
*  [Browser screen](https://doc.cuba-platform.com/manual-latest/screen_lookup.html) — screen with list of records
*  [Editor screen](https://doc.cuba-platform.com/manual-latest/screen_edit.html) — simple edit form for record

1. Select the **Entity browser and editor screens** template
1. Click **Create**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_02.png)

### Screen Designer

Studio has generated 2 screens. Let’s have a look at `sparepart-edit.xml`.
1. Select `sparepart-edit.xml` in the GENERIC UI section
1. Click **Edit**
1. CUBA Studio features a built-in WYSIWYG screens editor to speed up UI development
1. Click **Close**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_03.png)

### Data Binding

Components are connected with datasources which are configurable from the DATASOURCES tab. Datasources use JPQL queries to load data.

1. Select `sparepart-browse.xml`
1. Click **Edit**
1. Go to the DATASOURCES tab

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_04.png)

### Declarative UI Definition

UI is described declaratively using XML, we can see an example of the [descriptor](https://doc.cuba-platform.com/manual-latest/screen_xml.html) in the XML tab.
The XML view is synchronized with the graphical design, and if we make changes in XML, then the graphical view will be updated, and vice versa.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_05.png)

### Screen Controller

1. Go to the CONTROLLER tab
1. Apart from XML, Studio creates a [controller](https://doc.cuba-platform.com/manual-latest/screen_controller.html) for each screen, which is a Java class that implements the logic and handling component events
1. Click **Close**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_06.png)

## Screens for Client 

1. Open the DATA MODEL section of the navigation panel
1. Select the `Client` entity
1. Click **New -> Generic UI screen** 
1. Select **Entity browser and editor screens**
1. Click **Create**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_07.png)

## Screens for Mechanic

### View. Loading of Entity Graphs from DB

The `Mechanic` entity is linked to `User`. So, we need to load related `User` entity to display it in the browser and editor screens. In CUBA, this is done via special object —  [_View_](https://doc.cuba-platform.com/manual-latest/views.html), which describes what entity attributes should be loaded from the database. 
Let’s create a view for the `Mechanic` entity, which will include `User`.

1. Select the `Mechanic` entity
1. Click **New -> View**
1. Choose Extends view: `_local`, as we want to include all local attributes
1. Select the `user` attribute,
1. Specify `_minimal` view for this attribute. `_minimal` view includes only attributes that are specified in the instance name of an entity
1. Click **OK** to save the view

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_08.png)

### Generate Screens for Mechanic

1. Select the `Mechanic` entity
1. Click **New -> Generic UI screen**
1. Select **Entity browser and editor screens** template
1. Choose `mechanic-view` for both browser and editor screen
1. Click **Create**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_09.png)

## Screens for Order

### View for Order Browser and Editor

Now we need to create screens for the `Order` entity. We’ll also need to create a special view.

1. Open the DATA MODEL section of the navigation panel
1. Select the `Order` entity 
1. Click **New -> View**
1. Set Extends to `_local` to include all local properties
1. Tick `client`, `mechanic` and select the `_minimal` view for them
1. Tick `title` and `price` for parts
1. Click **OK** to save the view

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_10.png)

### Generate Screens for the Order Entity

1. Select the `Order` entity
1. Click **New -> Generic UI screen**
1. Select **Entity browser and editor screens** template
1. Choose `order-view` for both screens
1. Click **Create**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_11.png)

# Let's Test It

Our application is done, of course, to a first approximation.
Let’s compile and launch it!

1. Invoke the **Run -> Start application server** action from the menu.
1. Studio will deploy a local Tomcat instance in the project subdirectory, deploy the compiled application there and launch it.
1. Open the application by clicking a link in the bottom part of Studio.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/UI_12.png)

[next →](First-Launch-and-CRUD) 