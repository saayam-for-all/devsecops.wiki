# **SonarQube Setup and Integration with GitHub Java Project on AWS EC2**

**SonarQube** is an open-source platform for continuous inspection of code quality to perform automatic reviews with static analysis of code to detect bugs, code smells, and security vulnerabilities.

This guide will help you install SonarQube on an AWS EC2 instance, set up the required environment, and integrate it with a Java project hosted on GitHub.

---

## **Prerequisites**
1. AWS EC2 Instance (Ubuntu 20.04)
2. OpenJDK 17
3. SonarQube 10.x
4. Sonar Scanner
5. GitHub Repository (Java Project)
6. Maven 3.x
7. Docker Installed

---

## **Step 1: Launch an EC2 Instance**

- Launch an **Ubuntu 20.04 EC2 instance**.
- Ensure the security group has the following ports open:
  - Port **22 (SSH)**
  - Port **9000 (SonarQube)**
- SSH into your EC2 instance using:

```bash
ssh -i your-key.pem ubuntu@your-ec2-ip

Step 2: Install Java

Update and install Java 17:

sudo apt update
sudo apt install openjdk-17-jdk -y


Verify installation:

java -version

Step 3: Install and Run SonarQube using Docker

Install Docker:

sudo apt install docker.io -y


Start and enable Docker:

sudo systemctl start docker
sudo systemctl enable docker


Run the SonarQube container:

sudo docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community


Check container status:

sudo docker ps


Access SonarQube:

http://<your-ec2-public-ip>:9000


Default credentials:
Username: admin
Password: admin
(Change the password after first login.)

Step 4: Generate SonarQube Token

Log in to SonarQube dashboard → Administration → Security → My Account → Security → Tokens.

Generate a new token (e.g., sonar-token) and copy it.
(This will be used to authenticate your scanner.)

Step 5: Install Sonar Scanner

Download the latest Sonar Scanner:

wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip


Unzip and move to /opt:

sudo unzip sonar-scanner-cli-5.0.1.3006-linux.zip -d /opt
sudo mv /opt/sonar-scanner-5.0.1.3006-linux /opt/sonar-scanner


Add environment variables:

sudo nano ~/.bashrc


Add at the end:

export SONAR_SCANNER_HOME=/opt/sonar-scanner
export PATH=$SONAR_SCANNER_HOME/bin:$PATH


Apply and verify:

source ~/.bashrc
sonar-scanner -v

Step 6: Clone Your GitHub Repository
git clone https://github.com/<your-org>/<repo-name>.git
cd <repo-name>

Step 7: Configure SonarQube in Your Project

Create a file named sonar-project.properties in the project root.

Example:

sonar.projectKey=volunteer
sonar.projectName=volunteer
sonar.projectVersion=1.0
sonar.sources=src
sonar.language=java
sonar.sourceEncoding=UTF-8
sonar.host.url=http://<your-ec2-public-ip>:9000
sonar.login=<your-sonar-token>


If you have test reports:

sonar.junit.reportsPath=target/surefire-reports
sonar.jacoco.reportPaths=target/jacoco.exec

Step 8: Build the Project
mvn clean install
mvn test

Step 9: Run SonarQube Analysis

Execute the scan:

sonar-scanner


SonarQube will analyze code and send results to your dashboard.
Check console for success message:

ANALYSIS SUCCESSFUL, you can browse http://<your-ec2-public-ip>:9000/dashboard?id=volunteer

Step 10: Verify Analysis

Open SonarQube → Projects → volunteer.

Review issues, bugs, and vulnerabilities.

Quality Gate will show project status.

Step 11: Automate with GitHub Actions

Add .github/workflows/sonarqube.yml:

name: SonarQube Scan
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  build:
    name: Build and Analyze
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: 17
          distribution: 'temurin'
      - name: Cache Maven packages
        uses: actions/cache@v3
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-m2
      - name: Build with Maven
        run: mvn -B clean verify
      - name: SonarQube Scan
        run: mvn -B sonar:sonar -Dsonar.host.url=http://<your-ec2-public-ip>:9000 -Dsonar.login=${{ secrets.SONAR_TOKEN }}

Step 12: Secure SonarQube

Change admin password immediately.

Restrict EC2 port 9000.

Use HTTPS via Nginx reverse proxy.

Regularly update the SonarQube image.