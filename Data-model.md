## Client entity
1. Open the DATA MODEL section of the navigation panel
1. Click New -> Entity
1. Input Class name: **Client**
1. Click OK

### Entity designer
Here we can specify a parent class and corresponding table in the database, define attributes for an entity 
and manage other options.

Our class inherits StandardEntity ̶  the service class which supports Soft Deletion and contains a number of platform internal attributes (`createTs`, `createdBy` and others).

### Attribute editor
Attribute editor enables us to create or edit attribute and its parameters, such as Attribute type, Java Type, Read-only, Mandatory, Unique, etc.
1. Add a new attribute by clicking New
1. Enter Name: **name**
1. Select the Mandatory checkbox
1. Click Add

Similarly, we add phoneNumber and email.
1. Add phoneNumber as a mandatory attribute with the length of 20 and unique flag.
1. Add email as a mandatory attribute with the length of 50 and flagged as unique.

### Instance name
Instance name is a default string representation of Entity for user interface (tables, dropdown lists, etc).
1. Go to the Instance name tab
1. Select name and phoneNumber

### Generated source code for the Client entity

This is a regular Java class, annotated with the javax.persistence annotations and supplemented by CUBA annotations.
You can change the source code of an entity manually, and Studio will read your changes and apply those back to the model.
1. Click on the Source tab of the Entity designer

### DDL Scripts
This tab illustrates preview of SQL script for corresponding table creation.
1. Click on DDL Preview tab of the Entity designer
1. Click OK to save the Client entity

## Mechanic entity
1. Click New -> Entity
1. Input **Mechanic** as entity name and click OK
1. Create new attribute
1. Set attribute name to user
1. Set Attribute type: ASSOCIATION
1. Set Type: User [sec$User]

    The User entity is a standard entity used to operate with system users in the CUBA Platform.

1. Set Cardinality: MANY_TO_ONE
1. Select Mandatory checkbox
1. Click Add

### Mechanic entity — hourlyRate attribute
1. Click New to create attribute
1. Set Name: hourlyRate
1. Set Type: BigDecimal
1. Select Mandatory checkbox
1. Click the Add button

### Mechanic entity — instance name
1. Go to the Instance name tab
1. Select user for the Mechanic's instance name
1. Save the Mechanic entity by clicking OK

## SparePart entity
1. Create new entity with Class name: **SparePart**
1. Add the title attribute as a mandatory and unique String
1. Add the description attribute: String; check the Unlimited checkbox, so description will have unlimited length
1. Add the price attribute: mandatory, BigDecimal

### SparePart entity — instance name
1. Go to the Instance name tab
1. Select the title attribute for the SparePart instance name
1. Click OK to save the entity

# OrderStatus enum
To create the Order entity we’ll need to create the **OrderStatus** enum first.
1. Go to the DATA MODEL section in the navigation panel and click New -> Enumeration
1. Enter Class Name: OrderStatus
1. Add values:
    * NEW 10
    * IN_PROGRESS 20
    * READY 30
1. Click OK

### OrderStatus enum — source code
Similar to entities, we can check the generated Java code in the Source tab.
You can change the source code of enum manually here, and Studio can read it back from the source to its enum model.

## Order entity
1. Go to the DATA MODEL section of the navigation panel and click New -> Entity.
1. Set Order as the Class name
1. Add new attribute named client 
    * Attribute type: ASSOCIATION
    * Type: Client
    * Cardinality: MANY_TO_ONE
    * Mandatory: true
1. Similarly add the mechanic attribute with Type: Mechanic

### Order entity — description, hoursSpent, amount
1. Add description attribute: String, check the Unlimited length checkbox, so description will have unlimited length
1. Add hoursSpent attribute: Integer
1. Add amount attribute: BigDecimal

### Order entity — parts attribute
1. Create a New attribute: parts
     * Attribute type: ASSOCIATION
     * Type: SparePart
     * Cardinality: MANY_TO_MANY
1. Click on the Add button
1. Studio will offer to create a reverse attribute from the SparePart entity to link it to Order, just click No

### Order entity — status attribute
1. Create New attribute: status
1. Set Attribute type: ENUM
1. Set Type: OrderStatus
1. Click Add

### Order entity — done
1. Set Instance name for the Order entity to its description attribute
1. Check the attributes list of the Order entity: client, mechanic, description, hoursSpent, amount, parts, status
1. Click OK to save the entity

# Creating the data model

## Generate DB scripts
1. Click the Generate DB scripts link at the bottom of the DATA MODEL section
1. CUBA Studio has generated a script to create tables and constraints
1. Click Save and close
1. Studio has saved the scripts into a special directory of our project, so we will be able to access them if needed

## Create database
1. Invoke the Run — Create database action from the menu to create a database
1. CUBA Studio warns us that the old DB will be deleted, click OK
Studio outputs process stages to the log. When Build Successful message is shown, our DB is created.