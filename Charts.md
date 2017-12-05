Let’s assume our mechanic uses and likes the application but now he wants to add statistics. He wants a chart showing the number of orders per mechanic to reward them at the end of the month. To implement this functionality we’ll use the [**charts**](https://doc.cuba-platform.com/charts-latest/index.html) module of the CUBA platform, based on AmCharts.
It allows us to display interactive charts in a web application based on system data and specify chart configuration via XML.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_01.png)

## Add Chart Component to Screen

Let’s place the work distribution chart on the Mechanics browser screen.

1. Open the `mechanic-browse.xml` screen in Studio for editing
1. Place the cursor into the components palette, type **Chart**
1. Studio will filter the component list and show us components to display charts
1. Drag **PieChart** and drop it to the UI editor area
1. Set id for chart: `ratingChart`
1. Set width 100% and height 200px using **Properties** panel
1. Click **Apply** to save the screen

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_02.png)

## Load Data for Chart

To [load data](https://doc.cuba-platform.com/charts-latest/chart_data_binding.html) for our chart, let’s create a new datasource of [`ValueCollectionDatasource`](https://doc.cuba-platform.com/manual-latest/value_datasources.html) type.

1. Open the DATASOURCES tab and click **New**
1. Select `ValueCollectionDatasource` type in the Type field
1. Set the data source ID
1. Enter the query to get the number of orders for each mechanic: 
    `select o.mechanic.user, count(o.id) from workshop$Order o group by o.mechanic`
1. Click **Edit** and add the following properties: **mechanic** (class = `[workshop$Mechanic]`) and **count** (datatype = `long`)
1. Click **OK** 
1. Apply the changes

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_03.png)

Go back to the LAYOUT tab and set the newly created datasource for the chart.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_04.png)

## Adding Legend for Chart

1. Go to the XML tab 
1. Add **titleField** and **valueField** attributes to the chart element
1. Add legend to the chart:  <chart:legend position="LEFT"/>
1. Click **OK** to save the changes

```xml
<chart:pieChart id="ratingChart"
                datasource="ratingDs"
                height="200px"
                titleField="mechanic"
                valueField="count"
                width="100%">
    <chart:legend position="LEFT"/>
</chart:pieChart>
```

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_05.png)

Reopen Application — Mechanics mechanic browser.
Now we know exactly who should get a bonus.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/CH_06.png)

[next →](Reporting)