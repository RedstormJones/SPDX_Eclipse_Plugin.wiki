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

####Jonathan Freire e Silva ([jonathanPHP](https://github.com/jonathanPHP))

| Software Quality Analyst | Application Developer |
| ---- | ---- |
| <ul><li>Ensure Validated Deliverables Meet Designed Specifications</li><li>Execute Automated Testing</li></ul> | <ul><li>Develop Source Code</li><li>Maintain Existing Source Code</li><li>Unit Test Developed Source Code</li><li></li>Maintain Documentation for Source Code</ul> |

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
######TITLE:  A User Installs SPDX Eclipse Plugin
  1. **NAME:** Install SPDX Eclipse Plugin<br>
  2. **DESCRIPTION:** A developer using Eclipse IDE for open source software projects installs the SPDX Plugin for maintaining lincensing & copyright information within their source code.<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have Eclipse IDE installed
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** SPDX Eclipse plugin installed successfully and is available for use<br>
 - **END ON FAILURE:** Install failed for SPDX Eclipse plugin<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User downloads source files from the SPDX Eclipse Plugin Github repository packaged as a .tar file<br>
        2. User opens up the Install wizard in the Eclipse IDE using the following path starting from the Menu bar:
          Help -> Install New Software -> Add -> Archive
        3. User travels to where the source files were downloaded and selects the .tar file for install<br>

##### #2
######TITLE:  A User Creates an SPDX File for a new Eclipse Project
  1. **NAME:** Create SPDX File for new Eclipse project<br>
  2. **DESCRIPTION:** The user has open source software within an Eclipse IDE project repository and would like to create an SPDX file for the licensing & copyright information in the project source code<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have FOSSology installed and running locally
    - User must have DoSOCS installed and running locally
    - User must have Eclipse IDE installed
    - User must have licensing and/or copyright information in the Eclipse project source code
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The Eclipse project contains an SPDX file for all licensing & copyright information discovered within the project<br>
 - **END ON FAILURE:** No SPDX file is created and/or no legitimate licensing or copyright information was found during the project repository scan<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User executes the SPDX Eclipse plugin and the plugin's UI is displayed  <br>
        2. User specifies the path to the Eclipse project to be scanned in the SPDX plugin target input field and clicks 'Start' <br>
        3. The SPDX plugin commands FOSSology+SPDX to scan the project with the options set for SPDX file output <br>
        4. The SPDX plugin receives the project SPDX file from FOSSology+SPDX and places it in the projects directory

##### #3
######TITLE:  A User Updates an SPDX File for an Eclipse Project
  1. **NAME:** Update SPDX File for Eclipse Project<br>
  2. **DESCRIPTION:** The user has open source software within an Eclipse IDE project repository and would like to update an existing SPDX file for the licensing & copyright information in the project source code<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have FOSSology installed and running locally
    - User must have DoSOCS installed and running locally
    - There must be an existing SPDX document within the project repository to update
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The project contains an updated SPDX document accurately reflecting the changes made in the source code, overwriting the original SPDX document that was already there.<br>
 - **END ON FAILURE:** No SPDX document is found in the project or the original SPDX document has not been modified to reflect the licensing & copyright information change(s)<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User executes the SPDX Eclipse plugin and the plugin's UI is displayed  <br>
        2. User specifies the path to the Eclipse project to be scanned in the SPDX plugin target input field and clicks 'Start' <br>
        3. The SPDX plugin commands DoSOCS and FOSSology to scan the project with the options set for SPDX file output <br>
        4. The SPDX plugin receives the new SPDX file from DoSOCS and places it in the project's directory, overwriting the original SPDX file.

<br>

<a name="diagram1">Data Flow Diagram</a>
--

![](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/data_flow_diagram.jpg)