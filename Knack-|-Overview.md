[Knack](http://knack.com) is an online platform that lets you build custom business applications without writing code. We manage a growing suite of business applications built with Knack.

## When to Use Knack

## Minimum Project Requirements
- Application page in the [ATD Data Inventory](https://atd.knack.com/dts#datasets)

## Best Practices
**Project Documentation**

**Code Documentation**

**Code Versioning**

### Password Control

- Knack custom password settings
- ADFS

## Style Guide
 
TODO:
- Banner Image
- Colors
- Icons
- Layout

### Field Naming Conventions

Follow these guidelines when naming fields:

- Avoid special characters and double spaces unless absolutely necessary

- Use Title Case for fields that will be exposed to end-users in the app.

- Use UPPERCASE_SNAKE_CASE for fields that are not exposed to the user. Err on the side of longer names that describe functionality, and the field function should proceed it's description. Examples: `COUNT_TASKS_COMPLETED`, `SUM_ATTACHMENTS`.

- Use the (default) lower_case_object_name for connection fields, unless they are directly exposed to the user, in which case, use Title Case.

- Field names should not be renamed in a production application without following a change management process. This is critically important if the application has been integrated with external systems.

### Object Naming Conventions

- Knack objects should be named using lower_case_snake_case. No exceptions.

- In the Builder, Knack objects should be ordered alphabetically

- Renaming objects should follow a change management process, however renaming objects will not break API integrations.

## Knackpy
[Knackpy](https://github.com/cityofaustin/knackpy) is our Python client for interacting with Knack applications. We use it to integrate Knack with other software systems.

## ADFS Configuration

See [here](https://github.com/cityofaustin/transportation-data-tech/wiki/Knack-%7C-ADFS-Setup)

## Current Supported Applications

* Austin Transportation Data Tracker | Production

* ATD Visitor Sign-In

* Bike Share

* Data and Technology Services Portal

* Finance and Purchasing System

* ROW Portal

* Parking Enterprise Reporting Portal

* Street Banners Program Portal

## Knack Change Log

Whenever you make changes to a production Knack application, log those changes here. To do so:
   1.  Go to the change log (it's available via the Admin menu): [Change Log](https://atd.knack.com/dts#change-log/)/
   2.  Click Add Entry
   3.  Select the name of the app that you edited, along with a detailed description of the changes. Links to new       modules and service requests are welcome.
   4.  In the "tags" field, enter at least one keyword that is relevant to the change you made
   5.  Click Submit to save the entry.

## Knack Editing Calendar
Prior to editing Knack applications, it's important to log your work, and schedule, in the Knack Editing Calendar.  This helps those who'll be using the application of potential changes to the system, while using the system. If major changes are happening, the user may want to avoid the app until the maintenance/work is complete. Here are the steps:
   1.  Go to [DTS Portal ](https://atd.knack.com/dts#home2/)
   2.  Select any of the button options and **'Sign in'**
   3.  Choose '**Admin'** menu located in the banner
   4.  Select **'Knack Calendar'** from the list of values
   5.  Select the **'Date/Time'** to reflect your work (This will prompt more menu items)
   6.  Fill in all required information
   7.  Select **'Submit'**
