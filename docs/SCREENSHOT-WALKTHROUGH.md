# Screenshot-by-Screenshot Walkthrough

This guide follows the deployment flow in order. Each numbered section maps to exactly one screenshot. No screenshot is reused to describe a different step. Sensitive addresses and credentials have been redacted.

## 01 — Install Git on the build host

![Step 01](../screenshots/01-git-package-installation.png)

**What this screenshot shows:** The terminal shows `yum install git -y` and the package/dependency transaction. The screenshot captures the installation output in progress; successful Git use is confirmed separately by the subsequent repository clone.

**What we did:** Install Git so the build host and Jenkins can retrieve source code from GitHub.

**Command / console path:**

```bash
sudo yum install git -y
git --version
```

## 02 — Verify Maven and Java

![Step 02](../screenshots/02-maven-and-java-version.png)

**What this screenshot shows:** The terminal output reports Apache Maven 3.8.4, Maven home `/usr/share/maven`, Java 17.0.21, and Amazon Linux 2023 on x86_64.

**What we did:** This establishes the Maven/Java environment available to the build host at this point in the setup.

**Command / console path:**

```bash
mvn -version
java -version
```

## 03 — Clone the Cab Booking repository

![Step 03](../screenshots/03-clone-cab-booking-repository.png)

**What this screenshot shows:** The terminal shows `git clone` against the `abhi033333/cab-booking` repository. GitHub enumerates and receives the objects and completes delta resolution.

**What we did:** The source repository is downloaded into the `cab-booking` directory under `/opt`.

**Command / console path:**

```bash
cd /opt
git clone https://github.com/abhi033333/cab-booking.git
```

## 04 — Build the Taxi Booking web application with Maven

![Step 04](../screenshots/04-maven-build-success.png)

**What this screenshot shows:** The Maven output shows the web application being assembled and a final `BUILD SUCCESS` result. The build output references the `taxi-booking` web application.

**What we did:** The Maven packaging phase completed successfully on the build host.

**Command / console path:**

```bash
cd /opt/cab-booking/taxi-booking
mvn clean install
```

## 05 — Verify the generated WAR artifact

![Step 05](../screenshots/05-war-artifact-in-target.png)

**What this screenshot shows:** The `target` directory listing includes `taxi-booking-1.0.1.war`, the expanded `taxi-booking-1.0.1` directory, Maven archive metadata, and test output.

**What we did:** This confirms that the WAR package was generated and is available for deployment.

**Command / console path:**

```bash
cd /opt/cab-booking/taxi-booking/target
ls -lh
```

## 06 — Install Java 21 on the build host

![Step 06](../screenshots/06-install-java-21.png)

**What this screenshot shows:** The screenshot shows two unsuccessful package-name attempts followed by a successful installation of `java-21-amazon-corretto-headless.x86_64`. The transaction finishes with `Complete!`.

**What we did:** Java 21 was added after the earlier Maven version check, which had shown Java 17.0.21. Use the actual JDK directory when configuring Jenkins.

**Command / console path:**

```bash
sudo yum install java-21-amazon-corretto-headless.x86_64 -y
java -version
```

## 07 — Add the Jenkins repository and begin installation

![Step 07](../screenshots/07-add-jenkins-repository-and-install.png)

**What this screenshot shows:** The terminal downloads the Jenkins RPM repository file to `/etc/yum.repos.d/jenkins.repo`, then runs `yum install jenkins -y`. The package transaction starts.

**What we did:** This is the installation step; the next screenshot separately verifies the Jenkins service state.

**Command / console path:**

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo yum install jenkins -y
```

## 08 — Verify the Jenkins service

![Step 08](../screenshots/08-jenkins-service-active.png)

**What this screenshot shows:** `systemctl status jenkins` shows `Active: active (running)` and `enabled`. The Java process is started with Jenkins listening on HTTP port 8080.

**What we did:** Jenkins is installed, enabled at boot, and running on the build EC2 instance.

**Command / console path:**

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

## 09 — Verify Jenkins plugin downloads

![Step 09](../screenshots/09-jenkins-plugin-download-success.png)

**What this screenshot shows:** The Jenkins Plugin Manager download-progress page shows successful downloads for the visible plugin/dependency entries, including Git, credentials, Pipeline API and supporting libraries.

**What we did:** The visible plugin downloads succeeded. The screenshot is a partial view of the list, not a complete inventory of every installed plugin.

**Command / console path:**

```bash
Jenkins → Manage Jenkins → Plugins → Download progress
```

## 10 — Configure the Maven tool in Jenkins

![Step 10](../screenshots/10-jenkins-maven-tool-configuration.png)

**What this screenshot shows:** The Jenkins Tools page defines a Maven installation named `M2_HOME` with `MAVEN_HOME` set to `/opt/maven`; automatic installation is unchecked.

**What we did:** The job later selects this installation in its Maven build step. Verify that the path exists on the Jenkins controller before using the job.

**Command / console path:**

```bash
Jenkins → Manage Jenkins → Tools → Maven installations
```

## 11 — Configure the Git executable in Jenkins

![Step 11](../screenshots/11-jenkins-git-tool-configuration.png)

**What this screenshot shows:** The Git installation is named `git` and points to `/usr/bin/git`.

**What we did:** This tells Jenkins which Git executable to use when checking out the GitHub repository.

**Command / console path:**

```bash
Jenkins → Manage Jenkins → Tools → Git installations
```

## 12 — Configure the GitHub repository and branch

![Step 12](../screenshots/12-jenkins-source-code-management.png)

**What this screenshot shows:** The `web-app1` job is configured for Git. The repository URL is `https://github.com/abhi033333/cab-booking.git`, and the Branch Specifier is `*/prod`. The credentials selector is set to `- none -` in this screenshot.

**What we did:** Jenkins is configured to fetch the `prod` branch. This works without stored Git credentials only while the repository remains publicly readable.

**Command / console path:**

```bash
Jenkins job `web-app1` → Configure → Source Code Management → Git
```

## 13 — Configure Maven build and remote WAR deployment

![Step 13](../screenshots/13-jenkins-maven-build-and-tomcat-deploy.png)

**What this screenshot shows:** The Build Steps section selects Maven installation `M2_HOME` and goal `clean install`. The Post-build Actions section adds deployment of `**/*.war` with context path `/webapp`; the container type shown is `Tomcat 9.x Remote`.

**What we did:** This is the Jenkins job configuration connecting Maven packaging to the remote Tomcat deployment action. The screenshot does not clearly show a completed Tomcat URL field.

**Command / console path:**

```bash
Jenkins job `web-app1` → Configure → Build Steps / Post-build Actions
```

## 14 — Add a Jenkins credential for Tomcat deployment

![Step 14](../screenshots/14-jenkins-credential-entry.png)

**What this screenshot shows:** The Jenkins dialog is for adding a username/password credential. The password is masked in the supplied screenshot; the username and credential ID have been redacted in this repository copy.

**What we did:** Store the Tomcat deployment account in Jenkins Credentials and select that credential in the remote deployment action. Do not hard-code the password in a job field or commit it to Git.

**Command / console path:**

```bash
Jenkins job `web-app1` → Post-build Actions → Deploy WAR/EAR to a container → Credentials → Add
```

## 15 — Check Java and launch Tomcat

![Step 15](../screenshots/15-tomcat-java-and-startup-command.png)

**What this screenshot shows:** The terminal shows navigation into `/opt/tomcat/bin`, `java -version` reporting OpenJDK 27.0.1, and the `./startup.sh` command entered. The immediate startup response is not visible in this capture.

**What we did:** The later Tomcat Manager screenshot confirms that Tomcat was responding. This screenshot alone does not show the startup script output.

**Command / console path:**

```bash
cd /opt/tomcat/bin
java -version
./startup.sh
```

## 16 — Adjust the Tomcat Manager access context

![Step 16](../screenshots/16-tomcat-manager-context-config.png)

**What this screenshot shows:** The editor displays `/opt/tomcat/webapps/manager/META-INF/context.xml`. The default `RemoteCIDRValve` line is shown commented out in this capture.

**What we did:** This change was used in the captured setup to permit remote Manager access. Do not leave Manager open to the internet: restrict access to a trusted administrator IP or private management network.

**Command / console path:**

```bash
vi /opt/tomcat/webapps/manager/META-INF/context.xml
```

## 17 — Configure Tomcat Manager roles

![Step 17](../screenshots/17-tomcat-users-roles-redacted.png)

**What this screenshot shows:** The `tomcat-users.xml` file displays the built-in Manager roles, including `manager-gui` and `manager-script`. User/password entries from the original screenshot are covered because the visible values were weak demo credentials.

**What we did:** The Jenkins deployment account needs the `manager-script` role for scripted deployment. A separate `manager-gui` account can be used for browser administration. Replace all sample credentials with strong unique passwords.

**Command / console path:**

```bash
vi /opt/tomcat/conf/tomcat-users.xml
```

## 18 — Verify Jenkins Build #4

![Step 18](../screenshots/18-jenkins-build-4-success.png)

**What this screenshot shows:** The `web-app1` job page shows a green success indicator. The permalinks identify Build #4 as the last build and last successful build; Build #3 is shown as the previous failed build.

**What we did:** Build #4 is the successful Jenkins job run captured as the deployment proof. The screenshot does not show a push-trigger configuration.

**Command / console path:**

```bash
Jenkins → `web-app1` → Build History → Build #4
```

## 19 — Verify `/webapp` in Tomcat Manager

![Step 19](../screenshots/19-tomcat-manager-webapp-running.png)

**What this screenshot shows:** Tomcat Web Application Manager displays an `OK` message and lists `/webapp` with `Running` set to `true`.

**What we did:** This confirms that the application context is deployed and running in Tomcat.

**Command / console path:**

```bash
http://<TOMCAT_HOST>:8080/manager/html
```

## 20 — Verify the deployed Taxi Grabber page

![Step 20](../screenshots/20-taxi-grabber-web-app.png)

**What this screenshot shows:** The browser displays the Taxi Grabber web page under the `/webapp/` context path. The EC2 address and telephone numbers visible in the original image have been redacted.

**What we did:** This is the final browser-level verification that Tomcat is serving the web application. It confirms page rendering, not a completed booking workflow or database transaction.

**Command / console path:**

```bash
http://<TOMCAT_HOST>:8080/webapp/
```
