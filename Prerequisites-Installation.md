##### To simplify the installation process for the [FOSSology+SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin), ensure that the following applications/services have already been installed in the local development environment by stepping through the listed command(s) or bullet instructions: 
_ _ _


PREREQUISITES LIST|
-------------------

#### Java Development Kit (JDK) -- version 1.8 or higher 
The JDK provides a full featured environment for developing and deploying java code using a Java Standard Edition (JavaSE) platform, which includes a Java run-time environment (JRE). To install the JDK follow the instructions below:
 > Download the Java Platform (JDK) 8u40 `.tar.gz` archive binary from the [Java SE Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html?ssSourceSiteId=ocomen) webpage onto your local machine. 

 > Then change directory to the location where you would like the JDK to be installed and move the `.tar.gz` archive binary to that current directory.

 > Once placed in the desired location, run the following command to unpack the tarball and install the JDK: <br>
  * **`tar zxvf jdk-8u40-linux-x64.tar.gz`**

* For more information on the JavaSE version 8, visit the [Java Platform Standard Edition 8](https://docs.oracle.com/javase/8/docs/) Documentation webpages. 
* After installing, remember to remove the original `.tar.gz` file to save on disk space.

<br>
#### A Text Editor
A text editor will be needed to modify configuration files during the installation process. Using other text editors besides vim is permitted as this should not affect the FOSSology+SPDX Eclipse Plugin install.
  - **sudo apt-get install vim**

<br>
#### Perl Text::Template
FOSSology+SPDX uses perl's text template capabilities to consistently format documents used for licensing information processing and output.
  - **sudo perl -MCPAN -e shell**
  - **cpan[1]> install Text::Template**
    - To exit the CPAN shell type **'q'** or **'quit'** and press enter

<br>
#### Apache Web Server
To utilize FOSSology through it's web UI you will need to have a web server application installed and listening on localhost, port 80. See the [Apache download webpage](http://httpd.apache.org/download.cgi) for further installation information.
  - **sudo apt-get install apache2**

<br>
#### Postgresql Database
The FOSSology+SPDX Eclipse Plugin (and [FOSSology](https://github.com/fossology/fossology) in general) utilizes a relational database for accessing, storing and updating scanned licensing information. See the [Postgresql install guides](https://wiki.postgresql.org/wiki/Detailed_installation_guides) for further information.
  - **sudo apt-get install postgresql**

<br>
#### Git
To ensure that you will be able to download the FOSS0logy+SPDX module source files onto your machine, run the following command and install basic git tools:
  - **sudo apt-get install git**

---