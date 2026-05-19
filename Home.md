# Notes

## Objects

* **mapDesign** = polygons and more
* **assignee** = person or group (flag "group"), name (one special is "Congregation", which will not be published)
* **registry** = person, start and end, only registration flag
* **territory** = contains working data, mapDesign + list of registry, flags ("no contacts" for foreign languages)

## Workflow

### Designer Persona
* I switch to the **Designer Persona** with **F2**
* As a **DESIGNER** I draw polygons on a map
* With **CTRL+S** I can **save** them
* And I can exit the **drawingMode** with **ESC**
* I click on a polygon and assign it to a **TERRITORY**, inside a modal dialog I enter the number and name. If the territory already exist, I receive a warning, but still I can re-assign it
* I click on a polygon and **DELETE button** appears on top of the screen, which deletes the map directly, but only if it is not assigned to a **TERRITORY**. I can do that with **DEL key** as well.
* If it is assigned to a **TERRITORY** and I want to delete it, a dialogue appears asking if I'm sure
* I can delete a map design without a territory directly, without security question

One more thing ...

#### Foreign-Language Group
* I can setup a foreign language group
* * Give it a name
* * Assign a territory to the foreign language group

### Manager Persona
* I switch to the **Manager Persona** with **F3**
* As a **MANAGER** I click on a map and a modular dialog opens
* I assign a preacher (**ASSIGNEE**) to a territory and a new **RegistryEntry** appears. If more than 20 entries exist, the first in the list will be deleted.
* I can "register" a **TERRITORY** and a new **RegistryEntry** will be added, flagged as "registered". This does not change the time limit an assignee has to work the territory.
* If a ASSIGNEE does not exist, I can enter the new name into the inputfield
* An ASSIGNEE receives a UUID to their online DASHBOARD
* I can also **flag** an **ASSIGNEE** as a **GROUP**
* I see the **name** of the **ASSIGNEE** in the map inside the polygon of a territory
* Territories assigned to the Congregation are green, every other is
* * assigned (blue)
* * olderThan4Months (orange)
* * olderThan8Months (red)
* * noContacts (dark grey)
* I can flag a **TERRITORY** with **noContacts**, which appears in a special colour on the map
* I can write local notes accordingly to **DO NOT VISIT** addresses, and a map containing such notes is flagged and displayed with asterisk (*)
* I can **export** everything as **XLSX Worksheet**: https://docs.rs/rust_xlsxwriter/latest/rust_xlsxwriter/
* Whenever I make a change, a DISK symbol appears, so I know there is something to be done in order to sync it with the server
* * Saving syncs only maps to the server, nothing else
* * A map is a mapDesign.json object with a UUID, which contains data like NUMBER and NAME of the territory and the ASSIGNED DATE (yet no names, no point markers)
* A button shows all territories in a modal dialog
* * When I click on a territory button, I can see details of that territory, a table of **RegistryEntry** and the **ASSIGNEE**
* * I can delete here in this table single **RegistryEntry** or correct the time
* When I make a change in the **Registry** a new button appears showing me that a **SYNCHRONIZATION** is necessary.
* * The **SYNCHRONIZATION** with a remote website is done asynchronously and I get a confirmation if everything is in sync
* A button shows all **ASSIGNEE** in a modal dialog
* * each assignee is displayed in a table, with some details like how many territories they have (for example if sync was done)
* * I can flag an **ASSIGNEE** as a **GROUP**
* * I can assign an **ASSIGNEE** to a **GROUP** (which is another assignee flagged as a group)
* * an action button allows me to copy details of it into my ClipBoard, which contains some details like ...

````text
Dear Brother/Sister <name>,
your personal site with your assigned territories can be found here:
<url>

and you have currently these territories assigned to you:
2010 City A
2020 City A (*)
3010 ...

please note that the territories with the asterisk have notes.
````

or for a group

````text
GROUP <name>,
your assigned territories can be found here:
<url>
...
(rest similar as for individual person)
````

* There is a **SWITCH** for the use of a **UUID** or **PERMANENT LINKS**, for congregations which will use only the paper format
* * Permanent Links use the TerritoryNumber as ID
* * The Dashboard online will show then the entire map of the congregation (upload during sync)

* I can go to the **SETTINGS** and 
* * Setup the name of the congregation
* * Set the translation texts for relevant reports and Whatsapp ClipBoard texts and so on
* * Setup the PHP API (generate UUID for the file name and the password), which generates the file in the root folder
* * Set the SWITCH between UUID or PERMANENT LINKS with a button that syncs everything immediately online (with a warning that all data will be replaced)
* I can print all territories as **PDF** files, with 4 territories on one page with the number and name with just on button and the files are stored with the format <number1>_<number2>_<number3>_<number4>.pdf, in order that I can find them in the folder "data/pdf"

#### Foreign Language Group
* The group dashboard shows the own territories
* The export of reports is done separately, the file name includes the name of the group instead of the congregation name
* The overview of the territories is shown separately

### Group Leader Persona
This is an online only persona

* I receive a link (includes a UUID) with all details about the territories assigned to preachers, which includes data like
* * Territory Number and Name
* * Assigned Date
* * Shortened Name ("P.L.")
* * Link to the territory
* And I can see the territories assigned to the group as well

### Preacher Persona
This is an online only persona

* I receive a link (includes a UUID) to my dashboard, with all territories and details like Assigned Date and link to the territory

# Notes on documentation
* Make a video on how to use the feature "Drag Website to Dashboard on my Smartphone" (Android and iPhone) and help others how to set it up

# Developer Notes

Install PHP on Windows for local testing

````cmd
choco install php
````

Then inside a folder run ...

````cmd
php -S localhost:80
````