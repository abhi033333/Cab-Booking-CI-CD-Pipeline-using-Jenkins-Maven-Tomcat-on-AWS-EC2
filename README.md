# AWS-Based CI/CD Deployment of a Cab Booking Web Application

**Project title:** AWS-Based CI/CD Pipeline for a Cab Booking (Taxi Grabber) Web Application using Jenkins, Maven and Apache Tomcat

## Project overview

This project demonstrates a two-EC2 deployment workflow on AWS. The source code is hosted in GitHub. A Jenkins server on the build EC2 instance checks out the application, runs a Maven build, and deploys the generated WAR artifact to a separate Apache Tomcat EC2 instance. The deployed application is accessed through the Tomcat context path `/webapp`.

The supplied screenshots show a successful Maven package build, Jenkins job **Build #4** marked successful, the `/webapp` context running in Tomcat Manager, and the Taxi Grabber web page loading in a browser.

> **Scope note:** The evidence confirms that the web application was packaged and served from Tomcat. It does not demonstrate a completed real-world cab booking transaction, payment, database persistence, or automatic webhook-based triggering on every Git push. Those capabilities are not claimed here.

## Architecture and project flow

```mermaid
flowchart TD
    A[GitHub: cab-booking repository<br/>prod branch] --> B[EC2 1: Maven + Jenkins]
    B --> C[Jenkins checks out source]
    C --> D[Maven: clean install]
    D --> E[WAR artifact<br/>taxi-booking-1.0.1.war]
    E --> F[Jenkins deploys WAR<br/>to remote Tomcat]
    F --> G[EC2 2: Apache Tomcat]
    G --> H[Context: /webapp]
    H --> I[Browser: Taxi Grabber web application]
```

### AWS resources captured in the evidence

| Component | Role | Evidence-based details |
|---|---|---|
| EC2 instance 1 | Build and CI/CD host | Instance name `maven`; `t3.micro`; Linux/Unix; AWS Region `ap-south-1` (Mumbai) |
| EC2 instance 2 | Application server | Instance name `tomcat-server`; `t3.micro`; Linux/Unix; same VPC shown in the console evidence |
| Jenkins | CI/CD job orchestration | Version `2.580.2`; service shown as active; HTTP port `8080` |
| Maven | Build tool | CLI output shows Maven `3.8.4`; Jenkins tool alias is `M2_HOME` |
| Java | Runtime/build dependency | Maven CLI screenshot shows Java `17.0.21`; a later screenshot shows Java 21 installation; Tomcat host screenshot shows OpenJDK `27.0.1` |
| Apache Tomcat | WAR deployment/runtime | Download command targets Tomcat `10.1.61`; Tomcat Manager later confirms the server is responding and `/webapp` is running |
| GitHub | Source control | `https://github.com/abhi033333/cab-booking.git`; Jenkins branch specifier shown as `*/prod` |

Addresses, AWS account details, instance identifiers and sensitive credential values have been redacted from the repository screenshots. The two EC2 instance-summary screenshots were omitted from the public package because they added little implementation evidence while exposing AWS resource metadata; the build and application-server roles are documented from the remaining evidence.

## Repository contents

```text
aws-cicd-taxi-booking-project/
├── README.md
├── .gitignore
├── config/
│   └── tomcat-users.xml.example
├── docs/
│   ├── SCREENSHOT-WALKTHROUGH.md
│   ├── TROUBLESHOOTING.md
│   └── SECURITY.md
└── screenshots/
    ├── 01-git-package-installation.png
    ├── 02-maven-and-java-version.png
    ├── ...
    ├── 20-taxi-grabber-web-app.png
    └── troubleshooting/
        ├── jenkins-jdk-home-warning.png
        └── jenkins-initial-built-in-node-offline.png
```

Every main screenshot has exactly one numbered section in [`docs/SCREENSHOT-WALKTHROUGH.md`](docs/SCREENSHOT-WALKTHROUGH.md). Each section describes only the corresponding screenshot, the action taken, the visible evidence, and its result.

## Implementation summary

1. Provision two EC2 instances: a Maven/Jenkins build host and a separate Tomcat application host.
2. Install Git and verify Maven/Java on the build host.
3. Clone the `cab-booking` repository.
4. Build the project with Maven and verify the WAR artifact.
5. Install Jenkins and confirm that the service is active.
6. Configure Jenkins tools (Maven and Git).
7. Configure the `web-app1` freestyle job with the Git repository and `prod` branch.
8. Configure Maven goal `clean install` and a post-build WAR deployment action with context path `/webapp`.
9. Configure remote Tomcat Manager access and a deployment account.
10. Verify Jenkins Build #4, Tomcat Manager's `/webapp` status, and the browser page.

For the screenshot-by-screenshot instructions and commands, see the [Screenshot Walkthrough](docs/SCREENSHOT-WALKTHROUGH.md).

## Reproducing the workflow

### 1. Build host: install prerequisites

The captured Git install command is:

```bash
sudo yum install git -y
```

Check the installed tools:

```bash
git --version
mvn -version
java -version
```

The original CLI screenshot reports Maven `3.8.4` and Java `17.0.21`. A later screenshot shows Java 21 being installed on this host.

### 2. Clone and build the application

```bash
cd /opt
git clone https://github.com/abhi033333/cab-booking.git
cd /opt/cab-booking/taxi-booking
mvn clean install
```

The captured build output ends with `BUILD SUCCESS`. The WAR artifact shown in the `target` directory is:

```text
taxi-booking-1.0.1.war
```

### 3. Jenkins job configuration shown in the screenshots

| Jenkins setting | Captured value |
|---|---|
| Job name | `web-app1` |
| Source Code Management | Git |
| Repository URL | `https://github.com/abhi033333/cab-booking.git` |
| Branch specifier | `*/prod` |
| Maven installation | `M2_HOME` |
| Maven goals | `clean install` |
| Post-build action | Deploy WAR/EAR to a container |
| WAR/EAR files | `**/*.war` |
| Context path | `/webapp` |
| Container adapter shown | `Tomcat 9.x Remote` |

The Jenkins configuration screenshot shows a remote Tomcat credential being added. The password is not included in this repository. Create the credential in **Manage Jenkins → Credentials** and select it in the deployment action.

### 4. Tomcat host

The screenshots show a separate EC2 instance named `tomcat-server`, a Tomcat 10.1.61 download command, a Java version check, and the `./startup.sh` command. The later Tomcat Manager screenshot confirms that the server was reachable and that `/webapp` was running.

The deployment context path shown by Jenkins and Tomcat Manager is `/webapp`:

```text
http://<TOMCAT_PUBLIC_IP>:8080/webapp/
```

Use the Tomcat instance's current address, not the redacted address from the original screenshots.

## Important configuration checks before repeating the project

- **JDK path:** Jenkins must be given the JDK installation directory, not the `bin/java` executable. See [Troubleshooting](docs/TROUBLESHOOTING.md).
- **Maven path:** The CLI output reports Maven home `/usr/share/maven`, while Jenkins' tool definition shows `/opt/maven`. Verify that `/opt/maven/bin/mvn` exists on the Jenkins controller; otherwise set the tool path to the actual Maven home.
- **Tomcat adapter:** The Jenkins job screenshot shows `Tomcat 9.x Remote`, while the Tomcat download command targets Tomcat `10.1.61`. Check the installed Deploy to Container plugin's compatibility and select a matching adapter before reproducing the setup.
- **Tomcat URL:** The supplied job configuration screenshot does not clearly show a completed Tomcat URL value. Configure the actual remote Tomcat endpoint in Jenkins and test it from the Jenkins host.
- **Deployment credentials:** The supplied `tomcat-users.xml` screenshot contains weak demo credentials. They are redacted from this repository. Replace them with strong unique values before using the server.
- **Security:** Do not expose Jenkins or Tomcat Manager to the whole internet. Restrict inbound rules and Manager access to trusted IP addresses.

## Verification evidence

The final evidence is deliberately separated into three distinct steps:

1. **Jenkins:** `web-app1` Build #4 is marked successful. Build #3 is shown as a previous failure.
2. **Tomcat:** Tomcat Manager displays `/webapp` with `Running = true` and a successful `OK` message.
3. **Browser:** The Taxi Grabber page loads under `/webapp/`.

## Limitations and evidence boundaries

- The screenshots do not show the complete EC2 Security Group rules, the final Tomcat URL field in Jenkins, or a complete clean configuration export.
- The screenshots show a UI-based Jenkins freestyle job; no `Jenkinsfile` was supplied, so none has been invented for this repository.
- The final browser screenshot confirms that the page renders. It does not prove all backend booking features work.
- The Tomcat startup command is visible, but its immediate console response is not; the later Manager page is the evidence that Tomcat was running.

## Author / source

- Source application repository: [abhi033333/cab-booking](https://github.com/abhi033333/cab-booking)
- Deployment documentation and screenshots in this repository describe the AWS/Jenkins/Tomcat setup evidenced by the supplied screenshots.
