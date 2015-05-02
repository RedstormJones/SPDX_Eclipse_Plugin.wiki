|&nbsp;&nbsp;[Development Schedule](#schedule)&nbsp;&nbsp;|&nbsp;&nbsp;[Stakeholders](#stakeholders)&nbsp;&nbsp;| &nbsp;&nbsp;[Communication Plan](#communication)&nbsp;&nbsp; | 
| :-------: | :-------: | :-------: |

&nbsp;&nbsp;[Data Flow Diagram](#diagram1)&nbsp;&nbsp; | &nbsp;&nbsp;[Use Cases](#cases1)&nbsp;&nbsp; | &nbsp;&nbsp;[Administrator Roles](#administrator_roles)&nbsp;&nbsp; |
| :-------: | :-------: | :-------: |

<br>

<a name="schedule">Development Schedule</a>
-- 

Implementation for the plugin has been divided into four separate milestones each with different due dates and objectives:

- ~~[Milestone 1 (February 2nd, 2015)](https://github.com/TCF-30/SPDX_Eclipse_Plugin/wiki/Milestone-1)~~
- ~~[Milestone 2 (March 4th, 2015)](https://github.com/TCF-30/SPDX_Eclipse_Plugin/wiki/Milestone-2)~~
- [Milestone 3 (April 17th, 2015)](https://github.com/TCF-30/SPDX_Eclipse_Plugin/wiki/Milestone-3)
- [Milestone 4 (April 29th, 2015)](https://github.com/TCF-30/SPDX_Eclipse_Plugin/wiki/Milestone-4)

<br>

<a name="stakeholders">Stakeholders</a>
--

The [SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin) has a few primary stakeholders who can significantly influence the plugins development and a couple secondary stakeholders who may be indirectly impacted by the plugins outcome.

#### Primary Stakeholders

- Gary O’Neall ([goneall](https://github.com/goneall))
 - As the Founder and Principal Consultant for Source Auditor, Gary O'Neall is a primary stakeholder for the SPDX Eclipse Plugin because his general interest in [SPDX Tools](https://spdx.org/tools) and other software compliance tooling.
-  [Linux Foundation's SPDX Workgroup](http://www.linuxfoundation.org/collaborate/workgroups/spdx)

#### Secondary Stakeholders

- [Source Auditor](http://www.sourceauditor.com/About-us.php)
 - Because of Source Auditor's interests in software compliance, they are a secondary stakeholder because they may utilize the SPDX Eclipse Plugin utilizing many SPDX tools Gary O’Neall developed.
- Eclipse IDE Users
 - Individuals who utilize Eclipse and are also interested in software compliance may use the SPDX Eclipse Plugin to find and add licenses to software projects.

<br>

<a name="communication">Communication Plan</a>
--

A communication plan plays an integral role in keeping a project on task.  In order to promote project efficiency for the [SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin) the project administrators developed their own. 

#### Project Management Methodology

To make project communication easier between project administrators and collaborators, the agile scrum project management methodology is used by the team because it promotes rapid development with little documentation required.  Learn more, [here](https://www.scrumalliance.org/why-scrum).

#### Team Meetings & Communication

The project administrators currently host 3 types of meetings to gauge project progress, outlined below:

<br>

| Topic | Information | Media | Frequency | Days & Times
| ---- | ---- | ---- | ---- | ---- |
| Status | <ul><li>Weekly Status</li><li>Issues and Challenges</li></ul> | In-Person | 2x / Week | Mon / Wed, 4:15 pm - 4:30 pm |
| Backlog Refinement | <ul><li>Backlog Grooming</li></ul> | In-Person | Weekly | Mon, 4:30 pm - 5:30 pm |
| Retrospective | | In-Person | Monthly | 1st Mon of Month, 4:45 pm - 5:30 pm | 

If you would like to take part in team meetings, please contact rbeasley@unomaha.edu.

<br>

<a name="administrator_roles">Administrator Roles</a>
--

Listed below are the current administrators for the SPDX Eclipse Plugin and their respective roles and responsibilities for the project:

####Tyler Filkins ([TCF-30](https://github.com/TCF-30))

| Systems Architect | Database Administrator | Application Developer |
| ---- | ---- | ---- |
| <ul><li>Maintain System Requirements</li><li>Establish Source Code Hierarchy</li><li>Manage System Backups</li><li>Manage System Nightly Builds</li></ul> | <ul><li>Database Point of Contact</li><li>Optimize Database Performance</li><li>Modify Database Structure (As Needed)</li></ul> | <ul><li>Develop Source Code</li><li>Maintain Existing Source Code</li><li>Unit Test Developed Source Code</li><li></li>Maintain Documentation for Source Code</ul> |

####Ryan Beasley ([ryanbeaz](https://github.com/ryanbeaz)) 

| Project Manager | User Experience Designer | Application Developer |
| ---- | ---- | ---- |
| <ul><li>Manage Issues and Backlog</li><li>Maintain Development Schedule</li><li>Maintain Project Documentation</li><li>Organize Team Meetings</li></ul> | <ul><li>Develop an Intuitive Plugin Interface</li><li>Exceed User Needs While Designing Plugin Interface</li></ul> | <ul><li>Develop Source Code</li><li>Maintain Existing Source Code</li><li>Unit Test Developed Source Code</li><li></li>Maintain Documentation for Source Code</ul> |

<br>

<a name="cases1">Use Cases</a>
--

#### Format

###### TITLE: [USE CASE TITLE]
  1. **NAME:** [some variation of the title]<br>
  2. **DESCRIPTION:** [brief description of situation, use to provide necessary background]<br>
  3. **PRIMARY ACTOR(S):** [who's goal is being met, has primary interest in outcome]<br>
  4. **PRE-CONDITIONS:** [required conditions for the use case to occur]<br>
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** [condition required to be met]<br>
 - **END ON FAILURE:** [condition for which the primary actor's goal was not achieved]<br>
  6. **MAIN SUCCESS SCENARIO** [the most straight-forward scenario where the primary actor(s) accomplishes their goal]<br>
 - **FLOW OF EVENTS:**<br>
        1. step 1  <br>
        2. step 2  <br>
        3. step 3  <br>
        ...

#### Cases

##### #1
######TITLE:  Install SPDX Plugin to Eclipse
  1. **NAME:** Install SPDX Plugin to Eclipse<br>
  2. **DESCRIPTION:** Developers using the Eclipse IDE can install the SPDX plugin by adding the [org.spdx.spdxeclipse_1.0.0.0.jar](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Plugin%20Versions/Version%201.0/org.spdx.spdxeclipse_1.0.0.0.jar) file to the eclipse/plugin/ directory.<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - Eclipse IDE installed
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** SPDX Eclipse plugin installed successfully and produces .spdx documents for the file currently open in the Eclipse editor.<br>
 - **END ON FAILURE:** Plugin .jar file was not implemented into the Eclipse runtime environment successfully<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. Download the [org.spdx.spdxeclipse_1.0.0.0.jar](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Plugin%20Versions/Version%201.0/org.spdx.spdxeclipse_1.0.0.0.jar) file from the SPDX Eclipse Plugin repository<br>
        2. Copy or move .jar file into the eclipse/plugin/ directory under your local install of Eclipse.
        3. Start Eclipse or if already running, do a File->Restart for the runtime engine to pickup the newly added plugin .jar file <br>

##### #2
######TITLE:  A User Creates an SPDX Document for a Project File
  1. **NAME:** Create SPDX Document for Currently Open Eclipse Project File<br>
  2. **DESCRIPTION:** The user has open source software and copyright/licensing information within a file that is open in the Eclipse IDE editor. The user would like to create an SPDX document for the licensing & copyright information in this currently open file.<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have the SPDX Eclipse plugin installed and working properly.
    - User must have licensing and/or copyright information in the file that is currently open in the Eclipse editor.
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The Eclipse project repository contains an SPDX/ directory for all SPDX documents created for this particular project. The SPDX/ directory contains a new or updated SPDX document for the currently open file in the Eclipse editor.<br>
 - **END ON FAILURE:** No SPDX directory or document is created and/or no legitimate licensing or copyright information was found during the project repository scan<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User initiates the creation of a SPDX document using either the right-click popup menu or the Project dropdown menu.  <br>
        2. User specifies the SPDX document type by selecting either the JSON, RDF, or TAG submenu buttons under the 'Generate SPDX' menu button.  <br>
        3. The SPDX plugin commands DoSOCS to scan the currently open file.  <br>
        4. The SPDX plugin receives the SPDX document output from DoSOCS and writes it to a .spdx file in the SPDX/ directory within the project repository.  <br>
        5. The SPDX plugin refreshes the Eclipse instance to show the updated file changes in the Package Explorer view.  <br>

##### #3
######TITLE:  A User Updates a SPDX Document for a Project File
  1. **NAME:** Update SPDX Document for Currently Open Eclipse Project File<br>
  2. **DESCRIPTION:** The user has new or updated open source software and copyright/licensing information within a file that is open in the Eclipse IDE editor. The user would like to update an existing SPDX document for the new licensing & copyright information in the currently open file. <br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have the SPDX Eclipse plugin installed and working properly.
    - User must have new or updated  copyright/licensing information in the file that is currently open in the Eclipse editor.
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The Eclipse project repository contains an SPDX/ directory for all SPDX documents created for this particular project. The SPDX/ directory contains a new or updated SPDX document for the currently open file in the Eclipse editor.<br>
 - **END ON FAILURE:** No SPDX document is found in the project or the original SPDX document has not been updated to reflect the copyright/licensing information change(s)<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User initiates the creation of a SPDX document using either the right-click popup menu or the Project dropdown menu.  <br>
        2. User specifies the SPDX document type by selecting either the JSON, RDF, or TAG submenu buttons under the 'Generate SPDX' menu button.  <br>
        3. The SPDX plugin commands DoSOCS to scan the currently open file.  <br>
        4. The SPDX plugin receives the SPDX document output from DoSOCS and writes it to a .spdx file in the SPDX/ directory within the project repository - overwriting any existing document with the same name, if such a document exists.  <br>
        5. The SPDX plugin refreshes the Eclipse instance to show the updated file changes in the Package Explorer view.  <br>

<br>

<a name="diagram1">Data Flow Diagram</a>
--

![](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/SPDX-Eclipse-Plugin-DFD_updated.jpg)