# **SonarQube Setup and Integration with GitHub Java Project on AWS EC2**

This guide provides detailed, step-by-step documentation to:

- Set up **Docker** and **SonarQube** on an **AWS EC2** instance
- Connect it to a **GitHub-hosted Java project**
- Run **static code analysis** and view results in **SonarQube**

---

## **1. Launch AWS EC2 Instance**

- Launch an **EC2 instance** (Ubuntu 22.04 or later).
- Open ports:
  - **22 (SSH)**
  - **9000 (SonarQube UI)**

---

## **2. Install Docker**

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```
---

## 3. Run SonarQube Using Docker
```bash
sudo docker run -d --name sonarqube \
-p 9000:9000 \
sonarqube:community
```
* ● Wait ~1–2 mins for the service to be available
* ● Visit: http://<EC2-PUBLIC-IP>:9000 (e.g., http://54.204.141.246:9000)
* ● Default login: admin / admin

## 4. Create a New Local Project in SonarQube
*  1. Click Create Project → Create a local project
*  2. Set:
>   o Project Key: saayam-volunteer
>  o Display Name: Saayam Volunteer
*  3. Click Next

## 5. Generate Project Analysis Token
* ● Go to: ```bash My Account → Security → Generate Token ```
* ● Token type: Project Analysis Token
* ● Save the token (used for CLI scanner)

## 6. Install Java & Maven
```bash
sudo apt install openjdk-17-jdk maven -y
Set JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

## 7. Clone GitHub Repository
```bash
git clone https://github.com/saayam-for-all/volunteer.git
cd volunteer
```

## 8. Build the Project
mvn clean package -DskipTests
Skips tests to prevent Spring Boot context loading issues.

## 9. Install SonarScanner CLI
```bash
wget
https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-c
li-5.0.1.3006-linux.zip
unzip sonar-scanner-cli-5.0.1.3006-linux.zip
sudo mv sonar-scanner-5.0.1.3006-linux /opt/sonar-scanner
export PATH=$PATH:/opt/sonar-scanner/bin
```

## 10. Create sonar-project.properties
Create a file in the project root:
```bashnano sonar-project.properties ```

Paste the following:

```bash
sonar.projectKey=saayam-volunteer-main
sonar.projectName=Saayam Volunteer (Main)
sonar.projectVersion=1.0
sonar.sources=src
sonar.host.url=http://44.204.80.56:9000
sonar.login=sqp_e281fe7f28e9c8227234f011fc44a9d0246d2bc6
sonar.java.binaries=target/classes
```

Replace <YOUR_TOKEN> with the one generated earlier.

## 11. Run SonarQube Analysis
sonar-scanner
Expected output (at the end):
INFO: ANALYSIS SUCCESSFUL
INFO: EXECUTION SUCCESS

## 12. View the Results
Visit:
http://54.204.141.246:9000/dashboard?id=saayam-volunteer
* ● Quality Gate: Passed
* ● Issues, Duplications, Coverage shown in dashboard


✅ Final Status
* ● SonarQube instance: Running on EC2 (Docker)
* ● GitHub project: Analyzed successfully
* ● Code quality visible on custom dashboard
* ● Manual scanning setup is complete and validated