Fronting Tomcat with Apache Httpd server will enable better security and load balancing.

Following steps describe how to install Apache2 httpd webserver and configure it to front Tomcat.  We are going to use mod-jk connector for connecting Apache Webserver to Tomcat.

1. Install Apache2
 1. `sudo apt-get install apache2`
 2. This command will install apache2 webserver.  You can verify if the installation is successful by restarting apache2. `sudo /etc/init.d/apache2 restart`

2. Install mod-jk connector
        1. sudo apt-get install libapache2-mod-jk
        2. This command will install mod-jk connector.
        sudo ls /etc/apache/mods-enabled/
        3. This command will list the contents of the directory. Verify that you have two files jk.conf and jk.load
3. Create jk_workers.properties and place it in /etc/apache2 directory with the following contents
        # Define 1 real worker named CED2AR_worker
         worker.list=CED2AR_worker
         worker.CED2AR_worker.type=ajp13
         worker.CED2AR_worker.host=localhost
         worker.CED2AR_worker.port=8009
4. Update contents of /etc/apache2/mods-available/.jk.conf by updating line containing JkWorkersFile directive to  to 'JkWorkersFile /etc/apache2/jk_workers.properties'.  This will inform Apache jk-mod connector to use the worker defined in step3
5. Update contents of /etc/apache/sites-enabled/000-default file by adding a directive 'JkMount /CED2AR-web/ CED2AR_worker' within in the <VirtualHost *:80>  tag.
6. Configure Tomcat by adding the line `<Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />` with in the tag `<Service name="Catalina">` in /var/lib/tomcat7/conf/server.xml. This enable apache2 to talk to tomcat.
7. Disable tomcat serving on post 8080 by commenting following section in /var/lib/tomcat7/conf/server.xml
    ```
    <Connector port="8080" protocol="HTTP/1.1"  connectionTimeout="20000"  URIEncoding="UTF-8"  redirectPort="8443" />
    ```

    or adding address attribute to make it available only on local host

    ```
    <Connector port="8080" protocol="HTTP/1.1" address ='127.0.0.1'   connectionTimeout="20000"  URIEncoding="UTF-8"  redirectPort="8443" /> 
    ```

    (allows 8080 port is accessible to localhost. Useful if you want to access basex from CED²AR)


