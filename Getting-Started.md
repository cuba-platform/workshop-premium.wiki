## What is CUBA Platform?

CUBA Platform is a high-level Java framework for rapid enterprise software development.
The platform provides a rich set of features:

* Rich web/desktop UI
* CRUD
* Role-based and row-level security
* Reporting
* Charts
* Full-text search
* REST API
* Scalable deployment

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_01.jpg)

## What is CUBA Studio?

CUBA Studio is a web-based development tool that:
* Offers a quick way to configure a project and describe data model
* Manages DB scripts
* Enables scaffolding and visual design for the user interface
* Works in parallel with your favourite IDE: IntelliJ IDEA or Eclipse

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_02.png)

## Start CUBA Studio
1. Run CUBA Studio
1. Click **Start** in the launcher window
1. Go to the browser by clicking the Arrow button

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_03.png)

## Create a New Project

1. Click **Create New** on welcome screen
1. Fill up project name: _workshop_
1. Click **OK** and you’ll get into the CUBA Studio workspace

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_04.png)

## CUBA Studio Workspace

Using CUBA Studio you can easily create Entities, Screens and stubs for Services.
You can hide/show the Help panel using menu **Help** - **Show help panel**.

1. Click **Edit** in the **Project Properties** section.

    ![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_05.png)

    This is a page where we configure our project.
    The CUBA Platform [supports](https://doc.cuba-platform.com/manual-latest/dbms_types.html) PostgreSQL, MS SQL, Oracle and HSQL databases.

    ![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_06.png)

1. Select the checkboxes for **reports**, **fts** (full-text search) and **charts** in the [**App components**](https://doc.cuba-platform.com/manual-latest/app_components.html) section.

1. Click OK in the upper part of the page. 
1. Studio will warn us about changing the project build file, just click OK.
    
    ![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/GS_07.png)

    Studio will automatically add necessary dependencies and regenerate project files for IDE.

[next →](Data-Model) 