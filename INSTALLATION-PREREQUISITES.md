##### To assist with the installation process for the [FOSSology+SPDX Eclipse Plugin](https://github.com/TCF-30/SPDX_Eclipse_Plugin), ensure that the following applications/services have already been installed on your machine by executing (if necessary) the specified commands:
_ _ _
##### A Text Editor
Using other text editors besides vim should not affect the install process. A text editor may be needed to modify .conf (configuration) files during the FOSSology+SPDX Eclipse Plugin configuration. 
  - sudo apt-get install vim

##### Perl Text::Template
FOSSology+SPDX uses perl's text template capabilities to consistently format documents used for licensing information processing and output.
  - sudo perl -MCPAN -e shell
  - cpan> **install Text::Template**
- To exit the CPAN shell type **'q'** or **'quit'** and press enter

##### Apache Web Server
  - sudo apt-get install apache2

##### Postgresql Database
  - sudo apt-get install postgresql