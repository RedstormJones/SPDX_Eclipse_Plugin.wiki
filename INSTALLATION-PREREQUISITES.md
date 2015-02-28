##### To assist with the installation process for the [FOSSology+SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin), ensure that the following applications/services have already been installed on your machine by executing (if necessary) the specified commands:
_ _ _
#### A Text Editor
A text editor will be needed to modify configuration files during the installation process. Using other text editors besides vim is permitted as this should not affect the FOSSology+SPDX Eclipse Plugin install.
  - **sudo apt-get install vim**

#### Perl Text::Template
FOSSology+SPDX uses perl's text template capabilities to consistently format documents used for licensing information processing and output.
  - **sudo perl -MCPAN -e shell**
  - **cpan> install Text::Template**
    - To exit the CPAN shell type **'q'** or **'quit'** and press enter

#### Apache Web Server
To utilize FOSSology through it's web UI you will need to have a web server application installed and listening on localhost, port 80. [Apache](http://httpd.apache.org/download.cgi) is an open source web server application that can be downloaded and installed for free, and is recommended for supporting the FOSSology web UI.
  - **sudo apt-get install apache2**

#### Postgresql Database
The FOSSology+SPDX Eclipse Plugin (and FOSSology in general) utilizes a relational database for accessing, storing and updating scanned licensing information. [Postgresql](https://wiki.postgresql.org/wiki/Detailed_installation_guides) is an open source relational database application that can be downloaded and installed for free.
  - **sudo apt-get install postgresql**