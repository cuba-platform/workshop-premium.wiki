The platform has built-in functionality to manage [users](https://doc.cuba-platform.com/manual-latest/users.html) and [access rights](https://doc.cuba-platform.com/manual-latest/security_subsystem.html). This functionality is available from the **Administration** menu.

The CUBA platform security model is role-based and controls CRUD permissions for entities, attributes, menu items and screen components and supports custom access restrictions.

All security settings can be configured at runtime. There is also an additional facility to control row level access.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_01.png)

## Mechanic Role

We need the **Mechanic** [role](https://doc.cuba-platform.com/manual-latest/roles.html) for our application. A Mechanic will be able to modify an order and specify the number of hours they spent, and add or remove spare parts. The Mechanic role will have limited administrative functions. Only **admin** will be allowed to create orders, clients and spare parts.

1. Open Administration — Roles from the menu
1. Click **Create**
1. Set Name: _Mechanic_

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_02.png)

## Screen Permissions

We want to [restrict access](https://doc.cuba-platform.com/manual-latest/permissions.html) to administration screens for all Mechanic users, so let’s forbid the **Administration** menu and **Reports** menu items. Also, mechanics don’t need access to the mechanics and clients browsers, let’s forbid the corresponding screens.

1. Select **Reports** row in the table with **Screens**
1. Select **deny** checkbox at the right
1. Similarly deny access to **Administration**, **Clients** and **Mechanics**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_03.png)

## CRUD Permissions

1. Open the **Entities** tab
1. Select the `Client` entity and forbid **create**, **update** and **delete** operations
1. Same for the `Mechanic` and `SparePart` entities
1. For `Order` entity, we’ll restrict only **create** and **delete**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_04.png)

## Attribute Permissions

1. Open the **Attributes** tab
1. Select `Order` row and tick read-only for `client`, `mechanic` and `description`
1. Set **hide** for `amount` attribute
1. Click **OK** to save the role

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_05.png)

### New User

1. Open Administration — Users from the menu
1. Click **Create**
1. Set Login: jack
1. Specify password and password confirmation
1. Set Name: Jack
1. Add the Mechanic role to user Roles
1. Click **OK** to save the user
1. Click on exit icon at the top right corner of application window

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_06.png)

### Role-based Security in Action

1. Log in to the system as Jack
1. **Reports** and **Administration** menus are now hidden
1. Open Application — Orders from the menu
1. Edit an existing order
1. The **description**, **client** and **mechanic** fields are read-only
1. The **amount** field is hidden

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_07.png)

## Row Level Security

What about the visibility of orders for the mechanic? Let’s limit the list of displayed orders to the logged in mechanic's orders only. We will use the [Access Group](https://doc.cuba-platform.com/manual-latest/groups.html) mechanism for this.

1. Log out of the system
1. Log in as admin
1. Open Administration — Access Groups from the menu

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_08.png)

The groups have the hierarchical structure, where each element defines a set of constraints, allowing controlling access to individual entity instances (at the row level).

### Create an Access Group

1. Click Create — New
1. Set Name: Mechanics
1. Click **OK**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_09.png)

### Add Constraint for the Access Group

1. Open the [Constraints](https://doc.cuba-platform.com/manual-latest/constraints.html) tab for the newly created group
1. Click **Create** in the Constraints tab
1. Select Entity Name: `workshop$Order`
1. We can define what operation type we want to assign restriction to. Keep Operation Type: Read
1. Keep the **Check in database** check type to perform check on the database level, e.g. delete and update operations
1. Click the **Constraint Wizard** link

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_10.png)

1. Click **Add**
1. Expand the Mechanic field and select the child _User_ attribute
1. Click **OK** in the Define query window. 
1. The platform has generated the where clause as `{E}.mechanic.user.id = 'NULL'`, where `{E}` is a generic alias for the entity
1. Click the question mark located in the top-right corner of the **Where Clause** field to see what predefined constants can be used here. Change 'NULL' to `:session$userId`
1. Click **Test Constraint**
1. If test shows that constraint is valid, then click **OK**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_11.png)

### Assign Group to the User

1. Open Administration — Users from the menu
1. Edit the user with login: jack
1. Click on button […] at the right of the **Group** field
1. Select the Mechanics group
1. Click **Select**
1. Click **OK** to save the user

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_12.png)

### Create a Mechanic for the User

1. Open Application — Mechanics from the menu
1. Click **Create**
1. Select user: jack
1. Set Hourly Rate
1. Click **OK** to save the mechanic

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_13.png)

### Create an Order for the Mechanic

1. Open Application — Orders from the menu
1. Create an order for Jack
1. Log out of the system

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_14.png)

### Row Level Security in Action

We have restricted access to particular orders only for the mechanics who perform them. The access groups functionality allows you to configure the Row-level security in your application completely transparent for your application code without interfering with a screen code.

1. Log in to the system as Jack
1. Open Application — Orders from the menu
1. We see only one order for Jack!

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/SS_15.png)

[next →](Integration-with-IDE-and-Project-Structure) 