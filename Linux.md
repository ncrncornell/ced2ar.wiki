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

SSH to the production server and ensure software packages are up to date. (`sudo apt-get update`)

Make sure Java 7+ is installed, e.g.:

```
sudo apt-get install openjdk-7-jre
```

Install Tomcat and Tomcat admin:
```
sudo apt-get install tomcat7
sudo apt-get install tomcat7-admin
```

Switch the default jvm to the newly installed JDK. Note the path the installation by running `sudo update-alternatives --config java`. It should be under /usr/lib/jvm/, e.g. /usr/lib/jvm/java-7-openjdk-i386.  Set the `JAVA_HOME` variable in /usr/share/tomcat7/bin/cataina.sh to this value.

Add tomcat manager admin to /var/lib/tomcat7/conf/tomcat-users.xml (follow the instructions in the comments in tomcat-users.xml).

Change tomcat to port 80:

```
sudo touch /etc/authbind/byport/80
sudo chmod 500 /etc/authbind/byport/80
sudo chown tomcat7 /etc/authbind/byport/80
```

Add the following to /usr/share/tomcat7/bin/setenv.sh
```sh
CATALINA_OPTS="-Djava.net.preferIPv4Stack=true"
export JAVA_OPTS="-Dfile.encoding=UTF-8 -Xms128m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=256m"
```
Note the second line is memory settings for tomcat. These are the minimum requirements.
Also, the permsize arguments can be [removed in Java 8+](http://stackoverflow.com/questions/18339707/permgen-elimination-in-jdk-8).


Add the following to /etc/default/tomcat7
```
AUTHBIND=yes
```
Change the port number to 80 in /etc/tomcat7/server.xml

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

Change the following to /usr/share/tomcat7/bin/startup.sh

```sh
#Original:
# exec "$PRGDIR"/"$EXECUTABLE" start "$@"
#New:
exec authbind --deep "$PRGDIR"/"$EXECUTABLE" start "$@"
```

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
sudo apt-get dist-upgrade
sudo reboot
```

### Auto-updates

To enable install the auto update distribution and reboot the server.
```
sudo apt-get install cron-apt
```

You can verify this will be run daily by checking for the existence of `/etc/cron.daily/apt`.  You can edit the schedule of cron-apt in `/etc/cron.d/cron-apt` and the configuration in `/etc/cron-apt/config`. Activity can be checked in `/var/log/cron-apt/log`, including verification that `dist-upgrade` is being run.

