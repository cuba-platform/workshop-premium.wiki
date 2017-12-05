A rare business application goes without reports. That’s why our mechanic has asked us to make a [report](https://doc.cuba-platform.com/reporting-latest/), showing undertaken work for a certain period of time.

1. Open Reports — Reports from the menu
1. Click **Create — Using wizard**
1. Select Entity: **Order** (`workshop$Order`)
1. Set Template type: **XLSX**
1. Set Report Name: **Orders**
1. Select Report type: **Report for list of entities selected by query**
1. Click **Set query**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_01.png)

## Report Query Builder

**Report Wizard** allows us to create a [query](https://doc.cuba-platform.com/reporting-latest/wizard.html) using the graphical expressions constructor.

1. Click **Add**
1. Select the **Created at** attribute
1. Change operation for created condition to **[>=]**
1. Click **Add** once again
1. Select the Created at attribute
1. Change operation for created condition to **[<=]**
1. Click **OK**
1. Click **Next**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_02.png)

### Select Attributes for Report

1. Select Order attributes that the report will contain: **Created At**, **Description**, **Hours Spent**, **Status**
1. Click **OK**
1. Click **Next**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_03.png)

Click **Save** to save the report

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_04.png)

## Change Parameter Names

The Wizard will open the report editor so that we can make additional changes if needed.

1. Open **Parameters and Formats** tab
1. Edit the `CreateTs1` parameter
1. Set Parameter Name: **Start date**
1. Click **OK**
1. Edit the `CreateTs2` parameter
1. Set Parameter Name: `End date`
1. Click **OK**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_05.png)

### Set Up Cross Parameter Validation 

It would be a good idea to anticipate the incorrect user input of [report parameters](https://doc.cuba-platform.com/reporting-latest/parameters.html). So, let’s create a Groovy script that should check whether parameter values make sense in relation to each other. 

1. Expand **Cross parameters validation** section on the **Parameters and Formats** tab of the report editor.
1. Enter the script
1. Check the **Validate** checkbox
1. Click **Save and close**

```groovy
boolean startDateAfterEndDate =
        params.createTs1 > params.createTs2

if (startDateAfterEndDate) {
    invalid("Start date: ${params['createTs1']}	" +
            "is after End date: ${params['createTs2']}")
}
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_06.png)

## Run Report

1. Expand the **General** report group
1. Select the report
1. Click **Run**
1. Enter Start date and End date
1. Click **Run report**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_07.png)

The system has generated an XSLX file, we can download it and view its content. Due to the fact that the report templates have the same format as the one that is required for the output, we can easily prepare templates from customer’s report examples.

## Report Editor

You can also create reports manually using the [**Report editor**](https://doc.cuba-platform.com/reporting-latest/structure.html).  Data can be extracted via SQL, JPQL or even Groovy scripts. The template is created in XLS(X), DOC(X), CSV, HTML, JasperReports formats using standard tools. Report output can be converted to PDF.  

Also, using the Report editor you can specify users who will have access to the report, and system screens where it should appear.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/R_08.png)

[next →](Full-Text-Search) 