[Fronting Tomcat](http://people.apache.org/~mturk/docs/article/ftwai.html) with Apache Httpd server will enable better security and load balancing.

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
7. Disable tomcat serving on port 8080 by commenting following section in /var/lib/tomcat7/conf/server.xml
    ```
    <Connector port="8080" protocol="HTTP/1.1"  connectionTimeout="20000"  URIEncoding="UTF-8"  redirectPort="8443" />
    ```

    or adding address attribute to make it available only on local host

    ```
    <Connector port="8080" protocol="HTTP/1.1" address ='127.0.0.1'   connectionTimeout="20000"  URIEncoding="UTF-8"  redirectPort="8443" /> 
    ```

    (allows 8080 port is accessible to localhost. Useful if you want to access basex from CED²AR)

## Installing SSL on Apache

1. Enable Open SSl by running command 'sudo a2enmod ssl'
2. Restart apache to ensure ssl is enabled.  'sudo service apache2 restart'
3. Create a directory to keep certificates and keys.  'sudo mkdir /etc/apache2/ssl '
4. Generate a self-signed certificate using following command. Please use your website url when prompted for company name.  Rest of the prompts are optional.
    ```
    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/CED2AR.key -out /etc/apache2/ssl/CED2AR.crt
    ```
5. Copy the cer2ar.key and cdd2ar.crt tp /etc/apache2/ssl
6. Open default-ssl file in /etc/apache2/sites-available and add following lines 
    ```
    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl/apache.crt
    SSLCertificateKeyFile /etc/apache2/ssl/apache.key
    ServerName xxx.yyy.zzz.aaa:443
    ```
7. open 000-default file in /etc/apache2/sites-available and add following lines

    ```
    <VirtualHost *:443 >
            # The ServerName directive sets the request scheme, hostname and port that
            # the server uses to identify itself. This is used when creating
            # redirection URLs. In the context of virtual hosts, the ServerName
            # specifies what hostname must appear in the request's Host: header to
            # match this virtual host. For the default virtual host (this file) this
            # value is not decisive as it is used as a last resort host regardless.
            # However, you must set it for any further virtual host explicitly.
            #ServerName www.example.com
            ServerName xxx.yyy.zzz.aaa:443 
     
    SSLEngine on
    SSLCertificateFile  /etc/apache2/ssl/CED2AR.crt
    SSLCertificateKeyFile /etc/apache2/ssl/CED2AR.key       
    #SSLCertificateChainFile /etc/apache2/ssl/keychain.crt
    ServerAdmin webmaster@localhost
            DocumentRoot /var/www
     
            # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
            # error, crit, alert, emerg.
            # It is also possible to configure the loglevel for particular
            # modules, e.g.
            #LogLevel info ssl:warn
     
            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
     
            # For most configuration files from conf-available/, which are
            # enabled or disabled at a global level, it is possible to
            # include a line for only one particular virtual host. For example the
            # following line enables the CGI configuration for this host only
            # after it has been globally disabled with "a2disconf".
            #Include conf-available/serve-cgi-bin.conf
     
    JkMount /CED2AR-web* CED2AR_worker
    JkMount /BaseX73* CED2AR_worker
     
    </VirtualHost>
    ```
    and add `Redirect / https://xxx.yyy.zzz.aaa/` in port 80 virtual host to redirect the http traffic to https.