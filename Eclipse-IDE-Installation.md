##### Use the following instructions to properly download and install the Eclipse IDE. For more information on the Eclipse IDE see the [Eclipse Help documentation](http://help.eclipse.org/luna/index.jsp).
--

1. Download latest Eclipse IDE source files from http://eclipse.org/downloads/ to your local environment.


2. Use the following command to move the downloaded package to the /opt directory :
		
 - **sudo mv eclipse-java-luna-SR2-linux-gtk-x86_64.tar.gz   /opt/**


3. Travel to the /opt directory (execute **cd /opt**)


4. Unzip and download the Eclipse IDE using the following command :
		
 - **sudo tar -xvf eclipse-java-luna-SR2-linux-gtk-x86_64.tar.gz**


5. You will need to manually add the java runtime files from your JDK directory to the /opt/eclipse/ directory for Eclipse to run. Use the following command to accomplish this, replacing [path-to-jdk] with your path to the jdk/ directory :
		
 - **sudo cp  -R  [path-to-jdk]/jre/  /opt/eclipse/**


6. Create a new file named 'eclipse.desktop' in the /usr/share/applications/ directory by running the following command. Then populate it with the following code :
		
 - **sudo vim /usr/share/applications/eclipse.desktop** <br><br>

 > ##### Code to populate eclipse.desktop with: <br>
 > [Desktop Entry] <br>
 > Name=Eclipse <br>
 > Type=Application <br>
 > Exec=/opt/eclipse/eclipse <br>
 > Terminal=false <br>
 > Icon=/opt/eclipse/icon.xpm <br>
 > Comment=Integrated Development Environment <br>
 > NoDisplay=false <br>
 > Categories=Development;IDE; <br>
 > Name[en]=eclipse.desktop <br>


7. Run the following command to install the desktop file you just created :

 - **sudo desktop-file-install /usr/share/applications/eclipse.desktop**


8. [Optional] Use the following command to create a link file for running Eclipse from the command line :

 - **sudo ln -s /opt/eclipse/eclipse /usr/local/bin/**


9. [Optional] Use the following command to start Eclipse in the background from the command line (terminal will still be usable) :

 - **eclipse &**
<br>
