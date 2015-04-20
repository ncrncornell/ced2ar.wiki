The config files are found in the source code under:
/profiles/{profile name}/config.properties. 

When CED2AR is built the file can also be changed after being deployed to Tomcat:
/webapps/ced2ar-web/WEB-INF/classes/ced2ar-web-config.properties

If you imported the source code to your IDE, and ran in through Tomcat, CED2AR might be deployed under wtpwebapps in the Tomcat directory, rather than the webapps directory.

## Description of fields

baseXDB - The URL to the BaseX web application used as a database

**baseXReaderHash,basex.writer.hash,basex.admin.hash** - Base 64 hashes of service account credentials. Formatted with the syntax user:password.
For example, if the admin user has a password of admin, encoding admin:admin in BaseX yields YWRtaW46YWRtaW4=

Changing the passwords in the CED2AR config file also require changing the passwords in BaseX. See details here: https://github.com/ncrncornell/ced2ar/tree/master/BaseXTemplate

Find a base 64 encoder here: https://www.base64encode.org/

**basex.generate.random.passwords** - If ced2ar generates a random admin password on startup. Leave off.

**basex.allow.change.passwords=** If the /config UI allows the admin to change BaseX passwords after deployment

**e.api** - Editing api location, do not change

**port** - port on which the applications runs

**env.restricted ** - if true, the application will use local js/css

**pwd.israndom** - Creates random admin password, and locks down entire application on startup

_Bug report settings are as follows:_
**bug.report.email** - Admin to send to
**bug.report.sender** - Account to send from
**bug.report.pwd** - Base64 hash of password
**bug.report.enable** - If bug reporting is turned on

**schema.uri** - DDI schema URL, do not change

**pdf.enabled** - Whether or not to generate pdf codebooks
**pdf.generator.scheduled.task.cron.interval** -Seconds Minutes Hours Day_of_week Month Year
So 0 59 23 * * * will run everyday at 11:59:00pm

**pwd.hash** - hash of password for admin account under default authentication type

**authentication.type**= Either: OPENID,OAUTH2,DEFAULT. OPENID and OAUTH2 require additional configuration





