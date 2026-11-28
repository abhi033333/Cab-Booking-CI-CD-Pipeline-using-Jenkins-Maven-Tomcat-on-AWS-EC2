# Troubleshooting Notes

These items are kept outside the main project flow because the screenshots show warnings or intermediate states rather than the final successful configuration.

## 1. Jenkins JDK path warning

The Tools screenshot shows a JDK path entered as:

```text
/usr/lib/jvm/java-21-amazon-corretto.x86_64/bin/java
```

Jenkins warns that this is not a directory. The JDK tool's `JAVA_HOME` value should be the JDK installation directory, not the Java executable file:

```text
/usr/lib/jvm/java-21-amazon-corretto.x86_64
```

Verify the actual path on the Jenkins controller:

```bash
readlink -f "$(command -v java)"
```

If it returns a path ending in `/bin/java`, remove `/bin/java` when entering the JDK home in **Manage Jenkins → Tools → JDK installations**.

![Jenkins JDK path warning](../screenshots/troubleshooting/jenkins-jdk-home-warning.png)

## 2. Initial Built-In Node status

The initial Jenkins dashboard screenshot shows the Built-In Node as offline. A later screenshot records Build #4 as successful. The submitted screenshots do not show the exact action that changed the node/executor state, so this repository does not claim a specific fix.

Check **Manage Jenkins → Nodes** and confirm that an online executor is available before running a build.

![Initial Jenkins node status](../screenshots/troubleshooting/jenkins-initial-built-in-node-offline.png)

## 3. Maven path consistency

The Maven CLI output reports Maven home `/usr/share/maven`, whereas the Jenkins Maven tool screenshot sets `MAVEN_HOME` to `/opt/maven`. Confirm the configured directory is present on the Jenkins controller:

```bash
ls -l /opt/maven/bin/mvn
/opt/maven/bin/mvn -version
```

If it is not present, configure Jenkins with the real Maven home or install Maven at the path selected in the Jenkins tool definition.

## 4. Tomcat adapter compatibility

The Jenkins post-build action screenshot shows `Tomcat 9.x Remote`. The Tomcat download command captured for the application server targets Tomcat `10.1.61`. Verify that the installed Deploy to Container plugin supports the target Tomcat version and use a compatible adapter. The successful Build #4 and running `/webapp` evidence are retained, but the adapter/version mismatch should be checked before recreating the setup.

## 5. Tomcat Manager access

The Manager `context.xml` screenshot shows the default remote-address valve commented out. This can expose the Manager interface more broadly than intended. Restrict Manager access to a trusted IP/network instead of disabling restrictions for a public-facing server.

## 6. Tomcat user credentials

The submitted `tomcat-users.xml` screenshot contains weak demo values. They are redacted in the project. Rotate them immediately if they remain configured. See [`config/tomcat-users.xml.example`](../config/tomcat-users.xml.example) for a placeholder-only example.
