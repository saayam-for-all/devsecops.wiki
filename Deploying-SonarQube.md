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
```bash
---


3. Run SonarQube Using Docker
sudo docker run -d --name sonarqube \
-p 9000:9000 \
sonarqube:community
● Wait ~1–2 mins for the service to be available
● Visit: http://<EC2-PUBLIC-IP>:9000 (e.g., http://54.204.141.246:9000)
● Default login: admin / admin

## 4. Create a New Local Project in SonarQube
1. Click Create Project → Create a local project
2. Set:
o Project Key: saayam-volunteer
o Display Name: Saayam Volunteer
3. Click Next

## 5. Generate Project Analysis Token
