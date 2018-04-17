CED²AR can be run as a stand-alone "desktop" app. This works on Windows, Mac, and Linux, but is contingent on your local security policy configuration.

## Quickstart
* Download the latest "ced2ar.jar" file from a [release](https://github.com/ncrncornell/ced2ar/releases). Save it to a location of your choice
* Open a command line in that location:
   * Windows: Go to the folder where you saved the Jar file, and type "cmd" in the address window
   * Mac and Linux: Open a Terminal instance, and navigate to that location (e.g., `cd Downloads`)
* Start the CED²AR instance: `java -jar ced2ar.jar`
* Wait until the following text shows up (it changes at every restart of the app)
```
===== Password for CED2AR =====
1A2B3C4D5EXXXXXXX
===============================
```
* Open up a browser, and enter `localhost:8080/ced2ar-web/`
* In the prompt, enter user `admin` and the password from the text above

## Convenience script
<script src="https://gist.github.com/larsvilhuber/f8492e84c9fb0f6215a32ce308d4d82b.js"></script>
https://gist.github.com/larsvilhuber/f8492e84c9fb0f6215a32ce308d4d82b