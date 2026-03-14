# Enterprise CI/CD Pipeline with Jenkins, SonarQube, Nexus and Tomcat
This project demonstrates a complete DevOps CI/CD pipeline integrating Jenkins, SonarQube, Nexus, and Tomcat on AWS EC2.
The pipeline automates the entire process from source code checkout to application deployment.
---
## Architecture
Developer → GitHub → Jenkins Pipeline → SonarQube Analysis → Maven Build → Nexus Repository → Tomcat Deployment
---
## Infrastructure Setup
4 EC2 Instances were used:
• Jenkins Server  
• SonarQube Server  
• Nexus Repository Server  
• Tomcat Deployment Server  
---
## Pipeline Stages
1. Source Code Checkout  
Jenkins pulls application code from GitHub.
2. Code Quality Analysis  
SonarQube scans the codebase using Maven.
3. Build and Package  
Maven compiles the application and generates a WAR artifact.
4. Artifact Storage  
The WAR file is uploaded to Nexus repository.
5. Deployment  
After manual approval, Jenkins deploys the application to Tomcat.
---
## Tools & Technologies
- Jenkins
- Maven
- SonarQube
- Nexus Repository
- Tomcat
- Git & GitHub
- AWS EC2
- Linux
---
## Key Highlights
✔ Automated CI/CD pipeline  
✔ Integrated code quality analysis  
✔ Artifact management using Nexus  
✔ Controlled deployment with approval stage  
✔ Multi-server DevOps architecture
