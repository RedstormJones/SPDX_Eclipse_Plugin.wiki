The SPDX Eclipse Plugin team is proud to work with the open source community to deliver a plugin that simplifies the process of finding licensing and copyright information in software files.

<br>
<a name="contribute">How to Contribute</a>
--

**Thank you for your interest in improving and also contributing to the SPDX Eclipse Plugin**.  

In order for you to make intellectual property contributions now or in the future to the SPDX Eclipse Plugin, you must agree to and sign our [Contributor License Agreement](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Documents/contributor_license_agreement.md) ("CLA"). Once completed, it must be emailed to rbeasley@unomaha.edu. Once you have submitted your CLI to rbeasley@unomaha.edu, please allow up to 5 business days for the SPDX Eclipse Plugin administrators to approve or deny it. If you have any questions about this agreement, licensing, or anything related to intellectual property for the SPDX Eclipse Plugin, please send an email to rbeasley@unomaha.edu.

If your CLI has been approved, you may begin working on current issues and submit pull requests for the SPDX Eclipse Plugin.

<br>
<a name="development">Development Environment</a>
--

|&nbsp;&nbsp;[Install Prerequisite Software](#prerequisite)&nbsp;&nbsp;|&nbsp;&nbsp;[Setup Development Environment](#environment)&nbsp;&nbsp;|
| :-------: | :-------: |

<br>

<a name="prerequisite">Install Prerequisite Software</a>
--

More information to come.

<br>

<a name="environment">Setup Development Environment</a>
--

To setup your local development environment, please open Eclipse and perform the following steps:

#### Step #1

Select File and then click Import.

![Step #1](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_1.jpg)
<br>

#### Step #2

Open the Git folder, select the Projects from Git option, and click next.

![Step #2](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_2.jpg)
<br>

#### Step #3

Select the Clone URI option and click next.

![Step #3](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_3.jpg)
<br>

#### Step #4

Enter the following information into their respective sections:

**Location**<br>
*URI:* https://github.com/TCF-30/SPDX_Eclipse_Plugin.git<br>
*Host:* github.com<br>
*Repository Path:* /TCF-30/SPDX_Eclipse_Plugin.git<br>

**Connection**<br>
*Protocol:* https<br>

**Authentication**<br>
*User:* Your Github Username<br>
*Password:* Your Github Password<br>

Once this information is filled in, click next. 

![Step #4](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_4.jpg)
<br>

#### Step #5

Check all checkboxes which reference particular branches for the repository and click next. 

![Step #5](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_5.jpg)
<br>

#### Step #6

Enter the following information into their respective sections:

**Destination**<br>
*Directory:* Specify a directory for the SPDX Eclipse plugin source.<br>
*Initial Branch:* dev<br>

**Configuration**<br>
*Remote Name:* Specify a random remote name which will be used to call Git commands (irrelevant for configuration)<br>

Once this information is filled in, click next. 

![Step #6](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_6.jpg)
<br>

#### Step #7

Wait for the repository branches to be downloaded locally to the specified location.

![Step #7](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_7.jpg)
<br>

#### Step #8

Select Import Existing Projects option under Wizard for project import section and click next.

![Step #8](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_8.jpg)
<br>

#### Step #9

Please select all of the checkboxes under the Projects section and click finish.

![Step #9](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_9.jpg)
<br>

#### Step #10

Two individual code projects should not appear in the Project Explorer window.

![Step #10](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_10.jpg)
<br>

#### Step #11

Select File and then select Switch Workspace and click option.

![Step #11](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_11.jpg)
<br>

#### Step #12

Click browse and select the directory where the SPDX Eclipse Plugin source is downloaded.  Finally, select the checkbox for Working Sets and then click OK.  Your local development environment is now configured. 

![Step #12](https://github.com/TCF-30/SPDX_Eclipse_Plugin/blob/dev/Assets/Images/setup_development_environment/Step_12.jpg)
<br>