# Screenshot Selection and Cleanup

The source material contained 50 PNG files. Twenty files were exact byte-for-byte duplicates (10 duplicate pairs), so only one copy from each pair was considered. The repository contains a curated subset of unique screenshots, ordered by the workflow rather than the original upload grouping.

## Included in the main walkthrough

20 unique, ordered screenshots cover: build EC2, Git/Maven setup, repository checkout, successful WAR build, Jenkins install/service/tool/job configuration, Tomcat EC2/startup/Manager configuration, Jenkins Build #4, Tomcat Manager status, and final browser rendering.

## Included as troubleshooting evidence

- `jenkins-jdk-home-warning.png`: records the incorrect JDK executable path and Jenkins warning.
- `jenkins-initial-built-in-node-offline.png`: records the initial dashboard state. Later Build #4 is successful; the screenshot set does not document the exact node recovery action.

## Omitted from the main flow

- Exact duplicate `(1)` files: removed from the packaged repository; the original uploaded files were not changed.
- EC2 instance-summary screenshots for `maven` and `tomcat-server`: omitted because they mainly display AWS account/resource identifiers and network addresses; the server roles and essential configuration are described in the README.
- `154502` and `154600`: intermediate `JAVA_HOME` editing/path checks; the later Jenkins JDK warning is retained as the relevant troubleshooting record.
- `164458`: Jenkins plugin setup was still in progress; the later plugin download screenshot shows successful visible entries.
- `172404`: only shows a Tomcat download command typed at the prompt, without command completion output.
- `172841`: edits `host-manager` access, which is not required for the documented `/manager` deployment flow.
- `172953`: contains directory-navigation errors and file discovery; the actual Manager context and `tomcat-users.xml` edits are documented in their own screenshots.

The Tomcat Manager credentials screenshot has been redacted because it displayed weak demo username/password values. The final application screenshot has the EC2 address and template phone numbers redacted. These redactions do not change the technical steps represented by the screenshots.
