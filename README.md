# CI/CD Pipeline Project

This project demonstrates a **complete CI/CD pipeline** using Jenkins, SonarQube, Nexus, and Tomcat.  
The pipeline automates code checkout, quality checks, build, artifact management, and deployment.

---

## 🔹 Architecture Overview

1. **Jenkins Server** – Orchestrates the entire CI/CD pipeline.  
2. **SonarQube Server** – Performs code quality analysis.  
3. **Nexus Server** – Stores the generated build artifacts.  
4. **Tomcat Server** – Deploys the final application.

---

## 🔹 Pipeline Process

1. **Code Checkout**  
   - Jenkins pulls the latest code from the GitHub repository.

2. **Code Quality Analysis (CQA)**  
   - SonarQube scans the code using Maven.  
   - Provides code quality metrics and reports.

3. **Build & Test**  
   - Maven compiles and packages the application into a WAR file.

4. **Artifact Upload to Nexus**  
   - The generated WAR file is uploaded to Nexus repository for versioning and storage.

5. **Deployment to Tomcat**  
   - Manual approval step is used before deployment.  
   - The WAR file is deployed to Tomcat server for testing/production.

---

## 🔹 Tools & Technologies

- Jenkins (CI/CD Automation)  
- Maven (Build Tool)  
- SonarQube (Code Quality)  
- Nexus Repository (Artifact Management)  
- Tomcat (Deployment Server)  
- Git & GitHub (Version Control)  
- AWS EC2 (Hosting the servers)

---

## 🔹 Key Highlights

- Real **4-server CI/CD setup**  
- Integrated **SonarQube code quality checks**  
- Automatic **artifact upload** to Nexus  
- Deployment with **approval step** to Tomcat  
- Clean and modular **Jenkins pipeline**

---


Implemented an **end-to-end CI/CD pipeline** following industry-standard practices.
