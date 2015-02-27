##### To ease the installation process please ensure that the following applications/services are already installed and configured properly on your machine:

* Vim Text Editor                    --->(or any other text editor of your liking)
  - apt-get install vim

* Perl Text::Template
  - perl -MCPAN -e 'install HTML::Template'  
    --->(if this fails to work, please try to next set of commands)

  - perl -MCPAN -e shell
  - cpan> **install Text::Template**

* Apache Web Server
  - apt-get install apache2

* Postgresql Database
  - apt-get install postgresql