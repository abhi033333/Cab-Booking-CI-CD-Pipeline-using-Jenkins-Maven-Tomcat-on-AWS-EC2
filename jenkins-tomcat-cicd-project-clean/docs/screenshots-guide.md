# Screenshot Guide

Screenshots are arranged in the project execution order. Each item explains what the screenshot evidences and what was configured or verified.

## Step 1: AWS EC2 instance provisioned

![AWS EC2 instance provisioned](screenshots/01-aws-ec2-instance.png)

The EC2 instance used for the Tomcat application server is running. The instance details show the selected region, instance type, network and public/private addressing.

## Step 2: Download Apache Tomcat

![Download Apache Tomcat](screenshots/02-download-tomcat.png)

From the server terminal, move to the installation directory and download the selected Apache Tomcat 10.1.61 archive.

## Step 3: Verify Java and start Tomcat

![Verify Java and start Tomcat](screenshots/03-java-and-tomcat-startup.png)

Check the Java runtime, enter the extracted Tomcat bin directory and start Tomcat with the startup script.

## Step 4: Configure Java and Maven environment

![Configure Java and Maven environment](screenshots/04-configure-java-maven-environment.png)

Set JAVA_HOME and Maven-related environment variables in the shell profile, then update PATH so the tools can be called from the terminal.

## Step 5: Review Tomcat Manager access configuration

![Review Tomcat Manager access configuration](screenshots/05-tomcat-manager-context.png)

Inspect the Manager application context configuration. The Manager interface is used later to verify that the WAR deployment is running.

## Step 6: Install Jenkins plugins

![Install Jenkins plugins](screenshots/06-jenkins-plugins-installed.png)

Jenkins plugin installation completes successfully. The required build and source-control capabilities are available for job configuration.

## Step 7: Configure Maven in Jenkins

![Configure Maven in Jenkins](screenshots/07-configure-maven-in-jenkins.png)

Register the Maven installation in Jenkins Tools using the configured Maven home path.

## Step 8: Configure Git in Jenkins

![Configure Git in Jenkins](screenshots/08-configure-git-in-jenkins.png)

Set the Git executable path in Jenkins Tools so Jenkins can retrieve the application source repository.

## Step 9: Connect Jenkins job to GitHub

![Connect Jenkins job to GitHub](screenshots/09-configure-github-source.png)

Configure the job source code management with the cab-booking repository and the intended branch. Repository credentials should be managed securely when required.

## Step 10: Build WAR and deploy to Tomcat

![Build WAR and deploy to Tomcat](screenshots/10-build-and-deploy-steps.png)

The job runs Maven with clean install, then deploys the generated WAR artifact to the Tomcat container using the /webapp context path.

## Step 11: Verify successful Jenkins build

![Verify successful Jenkins build](screenshots/11-jenkins-build-success.png)

The Jenkins job web-app1 shows a successful build. This confirms the configured job completed its build/deployment workflow.

## Step 12: Verify application in Tomcat Manager

![Verify application in Tomcat Manager](screenshots/12-tomcat-manager-deployment.png)

Tomcat Manager lists the deployed /webapp application as running. This verifies the WAR is deployed in the Tomcat server.

## Step 13: Verify Cab Booking web application

![Verify Cab Booking web application](screenshots/13-cab-booking-webapp.png)

Open the deployed /webapp context in a browser and confirm the Cab Booking website renders. Phone numbers in this screenshot have been blurred for privacy.
