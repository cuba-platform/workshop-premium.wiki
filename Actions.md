## Standard actions

The standard screens contain **Create**, **Edit**, and **Remove** actions by default. Let’s add an action to export the order list to Excel.

1. Open `order-browse.xml` screen in Studio.
1. Select table component, go to properties panel
1. Click the **Edit** button near the `actions` property
1. Add a new action row to the list
1. Specify `id` as _excel_ for this action
1. Click **OK**

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/FL_08.png)

## Excel action

The platform has standard actions for common operations: **Create**, **Edit**, **Remove**, **Include**, **Exclude** (for sets), **Refresh**, **Excel**, and you can create your own actions.

1. Add a new button to the button panel (drag and drop it into the hierarchy of components)
1. Select `ordersTable.excel` action for the button using properties panel
1. Generate the button ID
1. Save the screen
1. Open/Reopen the Orders screen
1. Click **Excel** to export your orders to an XLSX file

![](https://github.com/gerlandiya/workshop-premium/blob/master/screenshots/FL_09.png)

[next →](Security)