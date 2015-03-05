### Use Case 1
#####TITLE:  A User Installs SPDX Eclipse Plugin
  1. **NAME:** Install SPDX Eclipse Plugin<br>
  2. **DESCRIPTION:** A developer using Eclipse IDE for open source software projects installs the SPDX Plugin for maintaining lincensing & copyright information within their source code.<br>
  3. **PRIMARY ACTOR(S):** The developer<br>
  4. **PRE-CONDITIONS:**<br>
    - User must have FOSSology+SPDX installed and running locally
    - User must have Eclipse IDE installed
  5. **POST-CONDITIONS**<br>
 - **END ON SUCCESS:** The Eclipse project contains an SPDX file for all licensing & copyright information discovered in the project<br>
 - **END ON FAILURE:** No SPDX file was created and/or there was legitimate licensing/copyright information that was not found by the scan<br>
  6. **MAIN SUCCESS SCENARIO**<br>
 - **FLOW OF EVENTS:**<br>
        1. User downloads .zip file from the SPDX Eclipse Plugin Github repository<br>
        2. User opens up the Install wizard in the Eclipse IDE using the following path starting from the Menu bar:
          Help -> Install New Software -> Add -> Archive
        3. User travels to where the .zip was downloaded and selects it for install<br>
        ...