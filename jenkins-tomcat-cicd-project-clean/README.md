# Jenkins CI/CD: Cab Booking Web Application

A hands-on deployment project demonstrating a Jenkins job that retrieves a Cab Booking web application from GitHub, builds a WAR with Maven, and deploys it to Apache Tomcat on an AWS EC2 instance.

## Project objective

Automate the application build and deployment workflow and verify the deployed web application through Tomcat Manager and a browser.

## Technology stack

- AWS EC2 (Linux server)
- Jenkins
- Git and GitHub
- Java
- Apache Maven
- Apache Tomcat
- Cab Booking web application (HTML/template web app packaged as a WAR)

## Architecture

```text
GitHub repository (cab-booking)
          |
          v
Jenkins job (web-app1)
          |  checkout source
          v
Maven: clean install
          |  creates WAR
          v
Deploy WAR to Tomcat on EC2
          |
          v
Tomcat Manager (/manager/html)
          |
          v
Cab Booking application (/webapp)
```

## Project flow

1. Launch and verify the EC2 instance for the Tomcat server.
2. Install/verify Java and prepare the Tomcat installation.
3. Configure the Java and Maven environment on the server.
4. Configure Tomcat Manager access for deployment verification.
5. Install Jenkins plugins and configure Git and Maven tools.
6. Create the `web-app1` job and connect it to the Cab Booking GitHub repository.
7. Configure the Maven build (`clean install`) and WAR deployment to the `/webapp` context.
8. Run the Jenkins job and verify a successful build.
9. Confirm `/webapp` is running in Tomcat Manager and open the application in a browser.

## Evidence and step-by-step screenshots

The curated screenshots are numbered in the order of the project workflow. Each image has a matching explanation in [Screenshot Guide](docs/screenshots-guide.md). Unnecessary duplicate and intermediate screenshots were removed.

## Security and privacy notes

- AWS account ID has been hidden in the screenshots.
- Browser address bars have been blurred to remove account-specific console URLs and host details.
- Phone numbers in the final application screenshot have been blurred.
- Do not commit AWS access keys, SSH private keys, Jenkins secrets, Tomcat passwords, or session tokens. Store deployment credentials in Jenkins Credentials and use placeholders in public documentation.
- For a public portfolio, restrict Tomcat Manager access to trusted IPs and use strong, unique credentials.

## Repository structure

```text
jenkins-tomcat-cicd-project/
├── README.md
├── docs/
│   ├── screenshots-guide.md
│   └── screenshots/
│       ├── 01-aws-ec2-instance.png
│       └── ...
└── .gitignore
```

## GitHub upload

Create an empty GitHub repository, then run these commands from this project folder:

```bash
git init
git add .
git commit -m "Document Jenkins Maven Tomcat CI/CD project"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```

Replace the remote URL with your repository URL.
