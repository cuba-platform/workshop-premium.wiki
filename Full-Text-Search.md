Our system stores information about spare parts, but there are quite a few of them. It would be useful to search them simply by typing a string like we google in a browser.

The CUBA Platform includes the Full Text Search module based on Apache Lucene. It indexes content, including files of different formats, and enables text search using this index.
Search results are filtered according to security constraints.

### Add spare parts

Open Application — Spare Parts from the menu
Add some spare parts
Use these spare parts in random orders

## Configure Full Text Search Index

1. Switch back to Studio
1. Go to Others section of the navigation panel
1. Click Edit for Full-Text Search configuration
1. By default, Studio has added all our entities to the index configuration. From this screen, we can manage entities and fields that will be indexed
1. Click OK

## Enable Full Text Search for the application

The further configuration will be done via the CUBA interface.

1. Open Administration — JMX Console from the menu
1. This is a web version of the console for the JMX interface; it allows us to manage internal system mechanisms
1. Find FtsManager using the Search by ObjectName field
1. Open FtsManager
1. Change the Enabled property to true

## Add records to index

1. Scroll down to see reindexAll and processQueue methods of FtsManager
1. Invoke the FtsManager reindexAll() method
1. Invoke the FtsManager processQueue() method
1. The system will display the current indexed number of records
1. Click Close

## FTS in action

1. Log out of the system
1. Log in again
1. In the application top panel, the search field will appear, allowing you to search through all added to FTS objects. 
1. Let's find something, for example, chainring. 
1. You will see the screen with search results, which contains not only spare parts, but also orders that have spare parts with this word in its name

## FTS integration with filters

But what if we want to search only for spare parts?
1. Open Application — Spare Parts from the menu
1. Select Full Text Search checkbox in the filter panel
1. The text field will appear
1. Let's enter something, for example, fork
1. Click Search
1. The table will display records that contain road in their description

So, now mechanics will be able to find spare parts by description quickly.