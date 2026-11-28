# Security Notes

This repository is intended as a portfolio/demo record. The original evidence was sanitized before inclusion.

- Do not commit AWS access keys, private SSH keys, passwords, tokens, or unredacted credentials.
- Replace all Tomcat sample credentials with strong unique values. Use a dedicated `manager-script` user for Jenkins deployment; keep GUI administration credentials separate.
- Store the deployment username/password in Jenkins Credentials. Reference the credential from the job; do not place the password in a command, `Jenkinsfile`, README, or Git repository.
- Restrict Jenkins and Tomcat port `8080` to trusted source IPs or a private management network. Do not use `0.0.0.0/0` for administrative interfaces.
- Restrict Tomcat Manager access with the `RemoteCIDRValve` (or equivalent network controls). Do not leave `/manager` or `/host-manager` open to the public internet.
- Prefer private connectivity between the Jenkins EC2 instance and Tomcat EC2 instance when they share a VPC. Only expose the application endpoint to the audiences that need it.
- The screenshots contain redactions for AWS account details, EC2 identifiers, public/private addresses, and demo phone/credential values. Keep future screenshots sanitized before committing them.
