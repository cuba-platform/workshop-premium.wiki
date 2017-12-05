It happens when one day someone has accidentally erased the order description. It is not appropriate to call the client on the phone, apologize and ask them to repeat the what needs to be done. Let’s see how this can be avoided. 

CUBA has a built-in mechanism to [track entity changes](https://doc.cuba-platform.com/manual-latest/entity_log.html), which you can configure to track operations with critical system data.
Let’s apply it to logging order changes.

1. Open Administration — Entity log from the menu
1. Go to the **Setup** tab
1. Click **Create**
1. Set 
    * Name: **Order** (`workshop$Order`)
    * Auto: `true`
    * Attributes: all
1. Click **Save**

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/AU_01.png)

## Audit in Action

1. Let's change an order description (or even clean it up)
1. Go back to the **View** tab of Administration — Entity Log page
1. Click **Clear** to reset security records filter
1. Click **Search**

The table shows changes and the user that made them, the changed fields and their new values. By sorting the changes by date and filtering them for a particular record, we’ll be able to restore the entire chronology of events.

![](https://github.com/cuba-platform/workshop-premium/blob/master/screenshots/AU_02.png)

[next →](REST-API) 