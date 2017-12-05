# Client entity

1. Open the DATA MODEL section of the navigation panel
1. Click **New -> Entity**
1. Input **Class name**: _Client_
1. Click **OK**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_01.png)

### Entity designer

Here we can specify a parent class and corresponding table in the database, define attributes for an entity 
and manage other options.

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_02.png)

Our class inherits [`StandardEntity`](https://doc.cuba-platform.com/manual-latest/base_entity_classes.html) ̶  the service class which supports [soft deletion](https://doc.cuba-platform.com/manual-latest/soft_deletion.html) and contains a number of platform internal attributes (`createTs`, `createdBy` and others).

### Attribute editor

Attribute editor enables us to create or edit attribute and its parameters, such as Attribute type, Java Type, Read-only, Mandatory, Unique, etc.

1. Add a new attribute by clicking **New**
1. Enter **Name**: _name_
1. Select the **Mandatory** checkbox
1. Click **Add**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_03.png)

Similarly, we add `phoneNumber` and `email`.

1. Add `phoneNumber` as a mandatory attribute with the length of 20 and unique flag.
1. Add `email` as a mandatory attribute with the length of 50 and flagged as unique.

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_04.png)

### Instance name

The [instance name](https://doc.cuba-platform.com/manual-latest/entity_class_annotations.html#namePattern_annotation) is a default string representation of Entity for user interface (tables, dropdown lists, etc).
1. Go to the INSTANCE NAME tab
1. Select `name` and `phoneNumber`

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_05.png)

### Generated source code for the Client entity

1. Click on the SOURCE tab of the Entity designer

This is a regular Java class, annotated with the `javax.persistence` annotations and supplemented by CUBA annotations.
You can change the source code of an entity manually, and Studio will read your changes and apply those back to the model.

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_06.png)

### DDL Scripts

This tab illustrates preview of SQL script for corresponding table creation.

1. Click on DDL Preview tab of the Entity designer
1. Click **OK** to save the Client entity

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_07.png)

# Mechanic entity

1. Click **New -> Entity**
1. Input _Mechanic_ as entity name and click **OK**
1. Create new attribute
1. Set the attribute's name to _user_
1. Set **Attribute type**: _ASSOCIATION_
1. Set Type: _User [sec$User]_
 
    The [`User`](https://doc.cuba-platform.com/manual-latest/users.html) entity is a standard entity used to operate with system users in the CUBA Platform.

1. Set Cardinality: _MANY_TO_ONE_
1. Select **Mandatory** checkbox
1. Click **Add**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_08.png)

### Mechanic entity — hourlyRate attribute

1. Click **New** to create attribute
1. Set **Name**: _hourlyRate_
1. Set **Type**: _BigDecimal_
1. Select **Mandatory** checkbox
1. Click the **Add** button

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_09.png)

### Mechanic entity — instance name

1. Go to the INSTANCE NAME tab
1. Select `user` for the Mechanic's instance name
1. Save the `Mechanic` entity by clicking **OK**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_10.png)

# SparePart entity

1. Create new entity with **Class name**: _SparePart_
1. Add the `title` attribute as a mandatory and unique String
1. Add the `description` attribute: String; check the **Unlimited** checkbox, so the description will have unlimited length
1. Add the `price` attribute: mandatory, BigDecimal

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_11.png)

### SparePart entity — instance name

1. Go to the INSTANCE NAME tab
1. Select the `title` attribute for the SparePart instance name
1. Click **OK** to save the entity

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_12.png)

# OrderStatus enum

To create the `Order` entity we’ll need to create the `OrderStatus` [enum](https://doc.cuba-platform.com/manual-latest/enum_attributes.html) first.

1. Go to the DATA MODEL section in the navigation panel and click **New -> Enumeration**
1. Enter **Class Name**: _OrderStatus_
1. Add values:
    * NEW 10
    * IN_PROGRESS 20
    * READY 30
1. Click **OK**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_13.png)

### OrderStatus enum — source code

Similar to entities, we can check the generated Java code in the SOURCE tab.
You can change the source code of enum manually here, and Studio can read it back from the source to its enum model.

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_14.png)

# Order entity

1. Go to the DATA MODEL section of the navigation panel and click **New -> Entity**.
1. Set _Order_ as the **Class name**
1. Add new attribute named _client_ 
    * **Attribute type**: _ASSOCIATION_
    * **Type**: _Client_
    * **Cardinality**: _MANY_TO_ONE_
    * **Mandatory**: _true_
    
    ![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_15.png)

    Similarly, add the mechanic attribute with **Type**: _Mechanic_

### Order entity — description, hoursSpent, amount

1. Add `description` attribute: String, check the **Unlimited length** checkbox, so the description will have unlimited length
1. Add `hoursSpent` attribute: Integer
1. Add `amount` attribute: BigDecimal

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_16.png)

### Order entity — parts attribute

1. Create new attribute: _parts_
     * **Attribute type**: _ASSOCIATION_
     * **Type**: _SparePart_
     * **Cardinality**: _MANY_TO_MANY_
1. Click on the **Add** button
1. Studio will offer to create a reverse attribute from the `SparePart` entity to link it to `Order`, just click No

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_17.png)

### Order entity — status attribute

1. Create new attribute: _status_
1. Set **Attribute type**: _ENUM_
1. Set **Type**: _OrderStatus_
1. Click **Add**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_18.png)

### Order entity — done

1. Set the instance name for the `Order` entity to its `description` attribute
1. Check the attributes list of the `Order` entity: `client`, `mechanic`, `description`, `hoursSpent`, `amount`, `parts`, `status`
1. Click **OK** to save the entity

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/DM_19.png)

[next →](Creating-the-database) 