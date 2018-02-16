1. Update 'version' in `pom.xml`.  
   - (The about.jsp no longer needs to be updated because it uses a build property value.)
2. Create a regular build (`mvn install`).
   - Copy `ced2ar-web.war` to `Binaries\Server`, overwriting the file there.
   - Save `Sources/target/ced2ar-web.war` for later upload to GitHub. 
3. _New for v2.9:_ Services are optional/experimental components.  They are designed to be updated independently of ced2ar-web.
   - New Server implementations can choose to install the [ced2ardata2ddi](https://github.com/ncrncornell/ced2ardata2ddi) service. (See: [CED2AR Configuration Files](https://github.com/ncrncornell/ced2ar/wiki/The-CED2AR-Configuration-Files#user-content-services) )
   - The desktop (binary) includes the service ([ced2ardata2ddi](https://github.com/ncrncornell/ced2ardata2ddi)).
4. Create a desktop (binary) build by following [these instructions](https://github.com/ncrncornell/ced2ar/tree/master/Binaries/Local#repackaging-or-rebuilding-the-local-binary).
   - Copy the resulting `ced2ar.jar` file to `Binaries\Local`, overwriting the file there. 
   - Save the `ced2ar.jar` file for upload to GitHub.
5. Commit the updates.
6. Create a release on GitHub.
   - Note any new features since the last release.
   - Upload the .jar and .war files to the GitHub release.
   - Upload the currently used `BaseX.war` file and `ced2ar.sh` script.
   - Upload any service files (`ced2ardata2ddi.war`) .