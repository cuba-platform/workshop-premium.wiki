The platform has built-in functionality to manage users and access rights. This functionality is available from the Administration menu.
The CUBA platform security model is role-based and controls CRUD permissions for entities, attributes, menu items and screen components and supports custom access restrictions.
All security settings can be configured at runtime. There is also an additional facility to control row level access.

## Mechanic role
We need the Mechanic role for our application. A Mechanic will be able to modify an order and specify the number of hours they spent, and add or remove spare parts. The Mechanic role will have limited administrative functions. Only admin will be allowed to create orders, clients and spare parts.
1. Open Administration — Roles from the menu
1. Click Create
1. Set Name: Mechanic

## Screen permissions
We want to restrict access to Administration screens for all Mechanic users, so let’s forbid the Administration menu and Reports menu items. Also, mechanics don’t need access to the mechanics and clients browsers,
let’s forbid the corresponding screens.
1. Select Reports row in the table with Screens
1. Select deny checkbox at the right
1. Similarly deny access for Administration,Clients and Mechanics

## CRUD permissions
1. Open the Entities tab
1. Select the Client entity and forbid create, update and delete operations
1. Same for the Mechanic and SparePart entities
1. For Order entity, we’ll restrict only create and delete

## Attribute permissions
1. Open the Attributes tab
1. Select Order row and tick read-only for client, mechanic and description
1. Set hide for amount attribute
1. Click OK to save the role

### New user
1. Open Administration — Users from the menu
1. Click Create
1. Set Login: jack
1. Specify password and password confirmation
1. Set Name: Jack
1. Add the Mechanic role to user Roles
1. Click OK to save the user
1. Click on exit icon at the top right corner of application window

### Role-based security in action
1. Login to the system as jack
1. Reports and Administrations menus are now hidden
1. Open Application — Orders from the menu
1. Edit existing order
1. The description, client and mechanic fields are read-only
1. The amount field is hidden

## Row level security
What about the visibility of orders for the mechanic? Let’s limit the list of displayed orders to the logged in mechanic's orders only. We will use the access group mechanism for this.
1. Log out from the system
1. Log in as admin
1. Open Administration — Access Groups from the menu

The groups have hierarchical structure, where each element defines a set of constraints, allowing controlling access to individual entity instances (at row level).

### Create an access group
1. Click Create — New
1. Set Name: Mechanics
1. Click OK

### Add constraint for the access group
1. Open the Constraints tab for the newly created group
1. Click Create in the Constraints tab
1. Select Entity Name: workshop$Order
1. We can define what operation type we want to assign restriction to. Keep Operation Type: Read
1. Keep the **Check in database** check type to perform check on the database level, e.g. delete and update operations
1. Click the Constraint Wizard link

### Add constraint for the access group
1. Click Add
1. Expand the Mechanic field and select the child User attribute
1. Click OK in the Define query window. 
1. The platform has generated the where clause as {E}.mechanic.user.id = 'NULL', where {E} is a generic alias for the entity
1. Click the question mark located in the top-right corner of the Where Clause field to see what predefined constants can be used here. Change 'NULL' to :session$userId
1. Click Test Constraint
1. If test shows that constraint is valid, then click OK

### Assign group to the user
1. Open Administration — Users from the menu
1. Edit the user with login: jack
1. Click on button […] at the right of the Group field
1. Select the Mechanics group
1. Click Select
1. Click OK to save the user

### Create a mechanic for the user
1. Open Application — Mechanics from the menu
1. Click Create
1. Select user: jack
1. Set Hourly Rate
1. Click OK to save the mechanic

### Create an order for the mechanic
1. Open Application — Orders from the menu
1. Create an order for Jack
1. Log out from the system

### Row level security in action
We have restricted access to particular orders only for the mechanics who perform them. The access groups functionality allows you to configure the Row-level security in your application completely transparent for your application code without interfering with a screen code.
1. Log in to the system as jack
1. Open Application — Orders from the menu
1. We see only one order for Jack!


