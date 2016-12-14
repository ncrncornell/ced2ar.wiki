1. Update 'version' in `pom.xml` and `about.jsp`
2. Create regular build (`mvn install`) and save `Sources/target/ced2ar-web.war` for later upload to GitHub. Also, copy `ced2ar-web.war` to `Binaries\Server`, overwriting the file there.
3. Create a desktop build by following [these instructions](https://github.com/ncrncornell/ced2ar/tree/master/Binaries/Local#repackaging-or-rebuilding-the-local-binary), and copy the resulting `ced2ar.jar` file to `Binaries\Local`, overwriting the file there.
4. Commit The updates.
5. Create a release on GitHub, noting any new features since the last release.