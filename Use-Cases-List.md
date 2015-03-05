### Use Case 1
#####TITLE:  A User Installs SPDX Eclipse Plugin
  1. **NAME:** Install SPDX Eclipse Plugin<br>
  2. **DESCRIPTION:** A developer using Eclipse IDE for open source software projects installs the SPDX Plugin for maintaining lincensing & copyright information within their source code.<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have FOSSology+SPDX installed and running locally
    - User must have Eclipse IDE installed
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** SPDX Eclipse plugin installed successfully and is available for use<br>
 - **END ON FAILURE:** Install failed for SPDX Eclipse plugin<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User downloads .zip file from the SPDX Eclipse Plugin Github repository<br>
        2. User opens up the Install wizard in the Eclipse IDE using the following path starting from the Menu bar:
          Help -> Install New Software -> Add -> Archive
        3. User travels to where the .zip was downloaded and selects it for install<br>

--

### Use Case 2
#####TITLE:  A User Creates an SPDX File for a new Eclipse Project
  1. **NAME:** Create SPDX File for new Eclipse project<br>
  2. **DESCRIPTION:** The user has open source software within an Eclipse IDE project repository and would like to create an SPDX file for the licensing & copyright information in the project source code<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have FOSSology+SPDX installed and running locally
    - User must have Eclipse IDE installed
    - User must have licensing and/or copyright information in the source code
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The Eclipse project contains an SPDX file for all licensing & copyright information discovered within the project<br>
 - **END ON FAILURE:** No SPDX file is created and/or no legitimate licensing or copyright information was found during the project repository scan<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User executes the SPDX Eclipse plugin and the plugin's UI is displayed  <br>
        2. User specifies the path to the Eclipse project to be scanned in the SPDX plugin target input field and clicks 'Start' <br>
        3. The SPDX plugin commands FOSSology+SPDX to scan the project with the options set for SPDX file output <br>
        4. The SPDX plugin receives the project SPDX file from FOSSology+SPDX and places it in the projects directory

--

### Use Case 3
#####TITLE:  A User Updates an SPDX File for an Eclipse Project
  1. **NAME:** Update SPDX File for Eclipse Project<br>
  2. **DESCRIPTION:** The user has open source software within an Eclipse IDE project repository and would like to update an existing SPDX file for the licensing & copyright information in the project source code<br>
  3. **PRIMARY ACTOR(S):** The developer/user<br>
  4. **PRE-CONDITIONS:** [required conditions for the use case to occur]<br>
    - User must have FOSSology+SPDX installed and running locally
    - There must be an existing SPDX document within the project repository to update
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The project contains an updated SPDX document accurately reflecting the changes made in the source code<br>
 - **END ON FAILURE:** No SPDX document is found in the project or the original SPDX document has not been modified to reflect the licensing & copyright information change(s)<br>
  6. **MAIN SUCCESS SCENARIO** [the most straight-forward scenario where the primary actor(s) accomplishes their goal]<br>
 - **FLOW OF EVENTS:**<br>
        1. User executes the SPDX Eclipse plugin and the plugin's UI is displayed  <br>
        2. User specifies the path to the Eclipse project to be scanned in the SPDX plugin target input field and clicks 'Start' <br>
        3. The SPDX plugin commands FOSSology+SPDX to scan the project with the options set for SPDX file output <br>
        4. The SPDX plugin receives the new SPDX file from FOSSology+SPDX and places it in the project's directory, overwriting the original SPDX file

---