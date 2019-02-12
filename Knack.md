[Knack](http://knack.com) is an online platform that lets you build custom business applications without writing code. We manage a growing suite of business applications built with Knack.

## When to Use Knack

**Is Knack the right Solution?**
Determining if Knack is the right solution, as with any tool, is through discovery, project requirements and specifications.  It sets the expectations for the project and demands accountability.  The DATMS project lead will need to compare and contrast, and identify differences and similarities among the project requirements and Knack capabilities.  Considerations might be if there are known limitations or gaps with the Knack OOB product, and can the gaps be supplemented with further API custom development.  Management would need to weigh the options of adding more time and resources over choosing another product that might satisfy all or most requirements.  I would suggest a requirements matrix.  

Other questions to ask are:
* Is the platform of choice Customizable?  
* Is the product of choice Expandable? 
* Is the product of choice Supported?
* Product Learn-ability?  How easy will it be for first time users or users with limited computer skills to complete the basic tasks?  Will there be a need for extensive training?
* Product Memorability? When users only need to perform a monthly task, how easy with this be without needing a refresher or retraining?
* Employee Efficiency? How quickly, and accurately, can users perform the tasks?  Too many mouse clicks, usability is not efficient as other products.
* Product aesthetics?  The product look and feel should be pleasing and considered in the evaluation. 
* Errors? How robust is the system in identifying and preventing errors?


## Minimum Project Requirements
- Application page in the [ATD Data Inventory](https://atd.knack.com/dts#datasets)

## Best Practices
**Project Documentation**

Technical documentation for any type of technical design work, especially the app work we perform using Knack, is key to support and explain product functionality, project related information and allow for discussing all significant questions arising between stakeholders and the development team.  All technical products, whether a single page application or a large, robust application, requires some level of related documentation.  There’s several types and levels of documentation created throughout the software development life cycle:

* **Planning**:  Stakeholders, UI team and dev team (for us, it may be the same person) all contribute to producing the WHAT and HOW of the system requirements.  
* **Analysis**: Analysis documentation captures and identifies project goals and functionality, finalize the technical specifications, requirements and finding solutions to potential road blocks or issues that could be challenging. 
* **Testing/QA**: Documentation should show to test and what to test.  Each individual test should trace back to, and satisfy, all individual requirements.  Products include Test Plans and test documentation.
* **End User/Customer Documentation**:  This level of documentation can show class diagrams, state diagrams, sequence diagrams and code comments.  End user documentation could include:
* **System documentation**:  Represents documents that describe the system itself and its parts. It includes requirements documents, design decisions, architecture descriptions, program source code, and help guides.
* **Installation Guides**: Covers manuals that are mainly prepared for end-users of the product and system administrators. User documentation includes tutorials, user guides, troubleshooting manuals, installation, and reference manuals.
* **Process documentation**: Represents all documents produced during development and maintenance that describe… well, process. The common examples of process-related documents are standards, project documentation, such as project plans, test schedules, reports, meeting notes, or even business correspondence.
* **User Manuals**: Shows install/uninstall/maintenance procedures which may include how to use the system.
* **Final Report**: Complete package of all reports and documentation.

**Code Documentation**

Keeping our code and data well organized and documented means keeping all files associated with the project organized, thus easily tracking and managing all key decisions with regard to them.  Creating a ‘ReadMe file’, which can take a variety of different forms and lengths, should describe the key code and data files of the project and how they interact. ReadMe files, which are ‘living documents’ throughout the lifecycle of the project, can include information on any user-written commands used as well as guidelines on interpretation of particular variables or processes.  Keeping this document current could make a huge difference when/if a project handoff occurs. 

**Code Versioning**

For collaborative work on code, we should consider using a web platform that facilitates collaborative code writing, as well as tracking versions and tasks (I think we’re currently using GitHub).  Choose a platform that can facilitate keeping track of files and information them over time.  Without version control, developers will eventually fall victim to overwriting good code or making changes to code that didn’t need changing. By not using a VCS, we are professionally negligent. 
Key options considerations/:  
* Open source?
* Centralized or distributed systems?
* Security features of the software?
* Do multiple people have access to submit changes? 
* Ability for tagging groups of files at any point in history so that one could return after time and the files were as they were when originally submitted to a journal for publication.  
* Ability to add notes and conversation between multiple users on individual files and/or lines of files, making it easy to browse important information about a project.
* Ability to visually track changes over time.  “Committed” file descriptions can be attached so there’s a record of thought process and directives.


### Password Control

- Knack custom password settings
- ADFS

## Style Guide
 
- Banner Image
- Colors
- Icons
- Layout

## Knackpy
[Knackpy](https://github.com/cityofaustin/knackpy) is our Python client for interacting with Knack applications. We use it to integrate Knack with other software systems.

## ADFS Configuration

Knack supports Active Directory Single Sign On (SSO). Here's how to set it up.

1. As a first step, open a help desk ticket and let them know you’d like to configure ADFS for one of your applications. They will need to provide you with their ADFS metadata, which contains configuration data for completing the setup. At time of writing, that data was available here:
https://sts.austintexas.gov/federationmetadata/2007-06/federationmetadata.xml

2. You will need to generate a self-signed private encryption key and public encryption certificate for your app. There are a lot of tools that do this, for example: https://www.samltool.com/self_signed_certs.php

    Store copies of your private key and x509 cert. Do **NOT** share the private key with anyone!

3. Now you’ll configure the authentication provider in your knack app. Open the Knack builder and navigate to the login page where you want to add ADFS. Click on the Login Form to bring up the editing interface.

4. From the Options tab, click on the link to Add a custom SSO provider. Complete the fields as follows:

**Provider type**: SAML 1.1 or 2.0

**Provider Entry Point**: Use the “EndpointReference” field in the CTM-provided metadata. Currently it is: `https://sts.austintexas.gov/adfs/ls/`

**Issuer**: Use the “xmlns” value from the EntityDescriptor in the metadata. Currently it is: urn:oasis:names:tc:SAML:2.0:metadata

**Identity Provider's certificate**: Find the provider certificate in the metadata under the Signature tag, then the KeyInfo tag, then the X509Certificate tag. You will need to copy the text from the certificate and paste it into the Knack field. Note that you will also need to prepend `-----BEGIN CERTIFICATE-----` and append `-----END CERTIFICATE-----` to the data you paste in the certificate field.

If you can’t figure out which cert to pull from the metadata, just ask CTM directly for their ADFS certificate.

**Private signing certificate**: Leave this blank.

**Decryption private certificate**: Paste your private key from step 2 here.

**Decryption public certificate**: Paste your public certificate from step 2 here.

**Logout URL**: Blank

**Authentication Context**: Blank

**ID Property**: Find the `windowsaccountname` claim assertion in the metadata. You will need to copy/paste the entire URI into the Knack form. Currently it is: `http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname`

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
