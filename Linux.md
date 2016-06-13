# Basic OS Setup

Once the server OS has been installed, you might want to do the following:

* Create generic user accounts (rather than root)
* Upload SSH public keys
* Add new users to sudo (visudo with NOPASSWD: option):

```
# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) NOPASSWD: ALL# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) NOPASSWD: ALL
```
* Modify SSH daemon to require keys, disallow password logins

```
# Change to no to disable tunnelled clear text passwords
PasswordAuthentication no
```
* Optional: add Google Authenticator authentication
* Update the system

# Distribution-specific notes

Different versions of each distribution may have variations in procedure that aren't explicitly addressed below; notes on these differences are welcome.

## Ubuntu

The core of these instructions are based on a [tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-16-04) from Digital Ocean.

SSH to the production server and ensure software packages are up to date. (`sudo apt-get update`)

Make sure Java 7+ and authbind are installed, e.g.:

```
sudo apt-get install openjdk-8-jre authbind
```

Add a user for tomcat:

```
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```

Install Tomcat 7+. For example, find the latest version on the [Tomcat 8 Download page](http://tomcat.apache.org/download-80.cgi) and retrieve it using curl, then extract in /opt and update permissions:
```
cd ~
curl -O http://apache.mirrors.ionfish.org/tomcat/tomcat-8/v8.0.33/bin/apache-tomcat-8.0.35.tar.gz
sudo mkdir /opt/tomcat
sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1

cd /opt/tomcat
sudo chgrp -R tomcat conf webapps
sudo chmod g+rwx conf
sudo chmod g+r conf/*
sudo chown -R tomcat webapps/ work/ temp/ logs/
```


Switch the default jvm to the newly installed JDK. Note the path the installation by running `sudo update-alternatives --config java`. It should be under /usr/lib/jvm/, e.g. /usr/lib/jvm/java-8-openjdk-amd64/jre. Set the `JAVA_HOME` variable in /opt/tomcat/bin/setenv.sh to this value; you will likely need to create the file in a new installation. The contents of the file should look like:

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
```

Make the file executable: 

```
chmod a+x /opt/tomcat/bin/setenv.sh
```

Add tomcat manager admin to /opt/tomcat/conf/tomcat-users.xml (follow the instructions in the comments in tomcat-users.xml); the result should look like:

```xml
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <user username="admin" password="***" roles="manager-gui,manager-script"/>
```

Change tomcat to port 80 (also do 443 for HTTPS):

```
sudo touch /etc/authbind/byport/80
sudo chmod 500 /etc/authbind/byport/80
sudo chown tomcat /etc/authbind/byport/80
```

Add the following to /etc/default/tomcat:
```
AUTHBIND=yes
```

Change the port number to 80 in /opt/tomcat/server.xml; if you are using SSL you can add another connector element for port 443. You will probably want to have `redirectPort="443"` set in the port-80 connector element if using SSL in order to prevent insecure connections.

```xml
<!-- <connector port"8080" ... -->
<connector port"80" ...
```

In the same connector element, add the following arguments for compression:

```xml
compression="on"
compressionMinSize="800"
noCompressionUserAgents="gozilla,traviata"
compressableMimeType="text/html,text/xml,text/plain, text/css, application/js"
```

Change the following to /opt/tomcat/bin/startup.sh

```sh
#Original:
# exec "$PRGDIR"/"$EXECUTABLE" start "$@"
#New:
exec authbind --deep "$PRGDIR"/"$EXECUTABLE" start "$@"
```

On Ubuntu 15.04+, if /etc/systemd/system/tomcat.service doesn't exist, create it. It should have contents like the following (but make sure to match the variables described above):

```
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=AUTHBIND=yes
Environment=JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre
Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment='CATALINA_OPTS=-Xms128m -Xmx512m -server -XX:+UseParallelGC -Djava.net.preferIPv4Stack=true'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

User=tomcat
Group=tomcat

[Install]
WantedBy=multi-user.target
```

Add the following to /opt/tomcat/bin/setenv.sh if using Ubuntu < 15.04,
otherwise change the same environment variables in the .service file above:

```sh
CATALINA_OPTS="-Djava.net.preferIPv4Stack=true"
export JAVA_OPTS="-Dfile.encoding=UTF-8 -Xms128m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=256m"
```
Note the second line is memory settings for tomcat. These are the minimum requirements. Also, the permsize arguments can be [removed in Java 8+](http://stackoverflow.com/questions/18339707/permgen-elimination-in-jdk-8).



Restart Tomcat

sudo /etc/init.d/tomcat7 restart # Ubuntu < 15.04 
```
sudo systemctl restart tomcat #  Ubuntu >= 15.04
sudo systemctl enable tomcat # start on boot; Ubuntu >= 15.04
```

Open `[hostname]/manager` in a browser and authenticate with previously set credentials.

###  Tomcat startup

All web files are in /var/lib/tomcat7/webapps.

Tomcat should auto-start; if using an older version of Ubuntu
you will need to create [/etc/init/tomcat.conf](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-14-04).

```
sudo /etc/init.d/tomcat7 start
```

To manually stop the server, cd to $BASE/services, and type

```
sudo /etc/init.d/tomcat7 stop
```

### One-time update
To update all packages currently installed:
```
sudo apt-get dist-upgrade
sudo reboot
```

### Auto-updates

To enable install the auto update distribution and reboot the server.
```
sudo apt-get install cron-apt
```

You can verify this will be run daily by checking for the existence of `/etc/cron.daily/apt`.  You can edit the schedule of cron-apt in `/etc/cron.d/cron-apt` and the configuration in `/etc/cron-apt/config`. Activity can be checked in `/var/log/cron-apt/log`, including verification that `dist-upgrade` is being run.


## Red Hat / CentOS

**CentOS/RedHat 7+ is currently unsupported with JSVC.** 

SSH to the production server and ensure software packages are up to date. (`sudo apt-get update`)

Make sure Java 7+ is installed, e.g.:

```
 yum install java-1.8.0-openjdk
```

Install Tomcat, Tomcat Admin, and Tomcat JSVC (JSVC shoudl only be necessary on Red Hat 7+):
```
yum install tomcat tomcat-admin-webapps tomcat-jsvc
```

Switch the default jvm to the newly installed JDK. Note the path the installation by running `sudo update-alternatives --config java`. It should be under /usr/lib/jvm/, e.g. /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.91-0.b14.el7_2.x86_64/. Set the `JAVA_HOME` variable in /usr/share/tomcat/bin/setenv.sh to this value; you will likely need to create the file in a new installation. The contents of the file should look like:

```bash
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.91-0.b14.el7_2.x86_64
```

Make the file executable: 

```
chmod a+x /usr/share/tomcat/bin/setenv.sh
```

You can check the version of Tomcat installed by running:

```
java -cp lib/catalina.jar org.apache.catalina.util.ServerInfo
```


Add tomcat manager admin to /usr/share/tomcat/conf/tomcat-users.xml (follow the instructions in the comments in tomcat-users.xml).

### Change tomcat to port 80

Change the port number to 80 in /usr/share/tomcat/conf/server.xml

```xml
<!-- <connector port"8080" ... -->
<connector port"80" ...
```

While in the same connector element, add arguments for compression:

```xml
compression="on"
compressionMinSize="800"
noCompressionUserAgents="gozilla,traviata"
compressableMimeType="text/html,text/xml,text/plain, text/css, application/js"
```

* Pre-Red Hat/CentOS 7

    Install 'authbind' if necessary.
    ```
    sudo touch /etc/authbind/byport/80
    sudo chmod 500 /etc/authbind/byport/80
    sudo chown tomcat /etc/authbind/byport/80
    ```
    
    Add the following to /etc/default/tomcat
    ```
    AUTHBIND=yes
    ```
    
    Change the following to /usr/share/tomcat/bin/startup.sh
    
    ```sh
    #Original:
    # exec "$PRGDIR"/"$EXECUTABLE" start "$@"
    #New:
    exec authbind --deep "$PRGDIR"/"$EXECUTABLE" start "$@"
    ```

    
* Red Hat/CentOS 7+ (systemd)
    _Currently unsupported._ 
    
Add the following to /usr/share/tomcat/bin/setenv.sh
```sh
CATALINA_OPTS="-Djava.net.preferIPv4Stack=true"
export JAVA_OPTS="-Dfile.encoding=UTF-8 -Xms128m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=256m"
```

Note the second line is memory settings for tomcat. These are the minimum requirements. Also, the permsize arguments can be [removed in Java 8+](http://stackoverflow.com/questions/18339707/permgen-elimination-in-jdk-8).


Restart Tomcat
```
sudo /etc/init.d/tomcat7 restart
```

Open `[hostname]/manager` in a browser and authenticate with previously set credentials.

###  Tomcat startup

All web files are in /var/lib/tomcat7/webapps.

Tomcat should auto-start. To manually start tomcat, type e.g.:

```
sudo /etc/init.d/tomcat7 start
```

To manually stop the server, cd to $BASE/services, and type

```
sudo /etc/init.d/tomcat7 stop
```

### One-time update
To update all packages currently installed:
```
sudo yum update
sudo reboot
```
