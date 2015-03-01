##### To assist with the installation process for the [FOSSology+SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin), ensure that the following applications/services have already been installed on your machine by executing (if necessary) the specified commands:
_ _ _
#### A Text Editor
A text editor will be needed to modify configuration files during the installation process. Using other text editors besides vim is permitted as this should not affect the FOSSology+SPDX Eclipse Plugin install.
  - **sudo apt-get install vim**

#### Perl Text::Template
FOSSology+SPDX uses perl's text template capabilities to consistently format documents used for licensing information processing and output.
  - **sudo perl -MCPAN -e shell**
  - **-cpan[1]>- install Text::Template**
    - To exit the CPAN shell type **'q'** or **'quit'** and press enter

#### Apache Web Server
To utilize FOSSology through it's web UI you will need to have a web server application installed and listening on localhost, port 80. See the [Apache download webpage](http://httpd.apache.org/download.cgi) for further installation information.
  - **sudo apt-get install apache2**

#### Postgresql Database
The FOSSology+SPDX Eclipse Plugin (and [FOSSology](https://github.com/fossology/fossology) in general) utilizes a relational database for accessing, storing and updating scanned licensing information. See the [Postgresql install guides](https://wiki.postgresql.org/wiki/Detailed_installation_guides) for further information.
  - **sudo apt-get install postgresql**

#### Git
To ensure that you will be able to download the FOSS0logy+SPDX module source files onto your machine, run the following command and install basic git tools:
  - **sudo apt-get install git**

_ _ _