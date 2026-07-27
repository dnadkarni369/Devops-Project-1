# Zomato CI/CD Pipeline with Jenkins, SonarQube, Trivy & Docker

This guide walks through setting up a complete CI/CD pipeline on AWS EC2 using Jenkins, SonarQube for code quality analysis, OWASP Dependency-Check and Trivy for security scanning, and Docker for building/deploying the application image.
**Project Link:** https://github.com/dnadkarni369/ZomatoCl-CD
## Steps Overview

1. [Launch an Ubuntu (22.04) T2 Large Instance](#step-1--launch-an-ubuntu-2204-t2-large-instance)
2. [Install Jenkins, Docker, and Trivy; create a SonarQube container](#step-2--install-jenkins-docker-and-trivy-create-a-sonarqube-container-using-docker)
3. [Install plugins: JDK, SonarQube Scanner, NodeJS, OWASP Dependency-Check](#step-3--install-plugins-jdk-sonarqube-scanner-nodejs-and-owasp-dependency-check)
4. [Create a pipeline project using a declarative pipeline](#step-4--create-a-pipeline-project-in-jenkins-using-a-declarative-pipeline)
5. [Install OWASP Dependency-Check plugin](#step-5--install-owasp-dependency-check-plugins)
6. [Docker image build and push](#step-6--docker-image-build-and-push)
7. [Deploy the image using Docker](#step-7--deploy-the-image-using-docker)
8. [Terminate the AWS EC2 instance](#step-8--terminate-the-aws-ec2-instances)

---

## Step 1 — Launch an Ubuntu (22.04) T2 Large Instance

Launch an AWS T2 Large instance using the **Ubuntu** AMI. Create a new key pair or use an existing one. Enable **HTTP** and **HTTPS** in the Security Group, and open all ports.

> ⚠️ Opening all ports is not a security best practice — this is only acceptable for learning purposes.

![EC2 instance setup](images/image1.png)

---

## Step 2 — Install Jenkins, Docker and Trivy. Create a SonarQube Container using Docker.

### I. Install Jenkins

Connect to your instance console and create the install script:

```bash
vim jenkins.sh
```

Paste the following:

```bash
#!/bin/bash
set -e

echo ">>> Removing old Jenkins repo config, key, and cached apt lists..."
sudo rm -f /usr/share/keyrings/jenkins-keyring.asc
sudo rm -f /etc/apt/sources.list.d/jenkins.list
sudo rm -rf /var/lib/apt/lists/*jenkins*

echo ">>> Downloading and installing Jenkins 2026 signing key..."
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key | \
  sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo ">>> Adding Jenkins apt repository entry..."
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

echo ">>> Refreshing apt package index..."
sudo apt-get clean
sudo apt-get update -y

echo ">>> Installing Java (dependency requirement) and Jenkins..."
sudo apt-get install -y fontconfig openjdk-21-jre
sudo apt-get install -y jenkins

echo ">>> Starting and enabling Jenkins service..."
sudo systemctl enable --now jenkins

echo ">>> Jenkins service status:"
sudo systemctl status jenkins --no-pager

echo ">>> Done. Jenkins should be available at http://<server-ip>:8080"
echo ">>> Initial admin password:"
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Run the script, then check the Jenkins service status and retrieve the initial admin password:

```bash
sudo systemctl status jenkins --no-pager
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Once Jenkins is installed, open **inbound port 8080** in your AWS EC2 Security Group (Jenkins runs on port 8080), then browse to:

```
<EC2 Public IP Address>:8080
```

![Jenkins unlock screen](images/image2.png)
![Jenkins plugin installation](images/image3.png)

Unlock Jenkins using the administrative password, and install the suggested plugins. Jenkins will install all required libraries.

![Jenkins installing plugins](images/image4.png)

Create an admin user, click **Save and Continue**, and you'll reach the Jenkins **Getting Started** screen.

![Jenkins getting started screen](images/image5.png)

### II. Install Docker

```bash
sudo apt-get update
sudo apt-get install docker.io -y
sudo usermod -aG docker $USER   # replace with your user, e.g. ubuntu
newgrp docker
sudo chmod 777 /var/run/docker.sock
```

After installing Docker, create a SonarQube container (remember to open port **9000** in the security group):

```bash
docker run -d --name sonar -p 9000:9000 sonarqube:community
```

SonarQube is now up and running:

![SonarQube container running](images/image6.png)

Log in with the default credentials, then change your password:

- **Username:** `admin`
- **Password:** `admin`

![SonarQube login screen](images/image7.png)

Update your password — this is the SonarQube dashboard:

![SonarQube dashboard](images/image8.png)

### III. Install Trivy

```bash
vi trivy.sh
```

```bash
# 1. Update certificates & install required tools
sudo apt-get update
sudo apt-get install -y wget apt-transport-https gnupg ca-certificates

# 2. Clean up any existing stale keyring or sources list
sudo rm -f /usr/share/keyrings/trivy.gpg /etc/apt/sources.list.d/trivy.list

# 3. Fetch the latest GPG key and convert it
wget -qO- https://aquasecurity.github.io/trivy-repo/deb/public.key | \
  gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

# 4. Add the repository (using "generic" instead of lsb_release)
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | \
  sudo tee /etc/apt/sources.list.d/trivy.list

# 5. Update index and install Trivy
sudo apt-get update
sudo apt-get install -y trivy
```

Next, log in to Jenkins and configure the pipeline.

---

## Step 3 — Install Plugins like JDK, SonarQube Scanner, NodeJS, and OWASP Dependency Check

### I. Install Plugins

- **SonarQube Scanner** (install without restart)
- **NodeJS Plugin** (install without restart)

![Plugin installation](images/image9.png)

### II. Configure Java and NodeJS in Global Tool Configuration

Install JDK on the EC2 instance:

```bash
sudo apt update
sudo apt install openjdk-21-jdk -y
```

Copy the Java path:

```bash
readlink -f $(which java)
```

Go to **Manage Jenkins → Tools** → add **JDK (17)** and install **NodeJS (16)** → click **Apply and Save**.

![Global tool configuration - JDK](images/image10.png)
![Global tool configuration - NodeJS](images/image11.png)

### III. Create a Job

Create a job named **Zomato**, select **Pipeline**, and click **OK**.

![Create pipeline job](images/image12.png)

### Configure the SonarQube Server in Manage Jenkins

Go to **Manage Jenkins → Tools** → install **SonarQube Scanner**.

![SonarQube Scanner tool configuration](images/image13.png)

Grab the public IP address of your EC2 instance (SonarQube runs on port 9000, e.g. `<Public IP>:9000`). In the SonarQube server, go to **Administration → Security → Users → Tokens** → give it a name and click **Generate Token**.

![Generate SonarQube token](images/image14.png)
![Copy SonarQube token](images/image15.png)

Copy the token, then in Jenkins go to **Dashboard → Manage Jenkins → Credentials → Add Secret Text**:

![Add Jenkins credential](images/image16.png)

Now go to **Dashboard → Manage Jenkins → System** and configure the SonarQube server:

![Configure SonarQube server in Jenkins](images/image17.png)

In the SonarQube dashboard, also add a quality gate webhook:

**Administration → Configuration → Webhooks**

![SonarQube webhook configuration](images/image18.png)

In the URL field of the quality gate webhook, use:

```
http://<jenkins-public-ip>:8080/sonarqube-webhook/
```

![Webhook URL configuration](images/image19.png)

Add the following to your Jenkins pipeline script:

```groovy
pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        nodejs 'NodeJS-24'
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from Git') {
            steps {
                git branch: 'main', url: 'https://github.com/dnadkarni369/Zomato-CI-CD.git'
            }
        }

        stage('Sonarqube Analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=zomato \
                        -Dsonar.projectKey=zomato '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'Ssonarcube-token'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh "npm install"
            }
        }
    }
}
```

To view the report, go to the SonarQube server → **Projects**. You'll see the report generated with a passing status (~1.3k lines analyzed). For a detailed breakdown, check **Issues**.

![SonarQube analysis report](images/image20.png)
![SonarQube issues detail](images/image21.png)

---

## Step 5 — Install OWASP Dependency Check Plugins

Go to **Dashboard → Manage Jenkins → Plugins → OWASP Dependency-Check**, install it without restart.

![Install OWASP Dependency-Check plugin](images/image22.png)

After configuring the plugin, configure the tool:

**Dashboard → Manage Jenkins → Tools**

![Configure OWASP Dependency-Check tool](images/image23.png)

Click **Apply and Save**, then add the following stages to your pipeline:

```groovy
stage('OWASP FS SCAN') {
    steps {
        dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit',
            odcInstallation: 'DP-check'
        dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
    }
}

stage('TRIVY FS SCAN') {
    steps {
        sh "trivy fs . > trivyfs.txt"
    }
}
```

Build the pipeline — a vulnerability graph and status report will be generated.

![Dependency-check vulnerability graph](images/image24.png)

---

## Step 6 — Docker Image Build and Push

Install the Docker tool: **Dashboard → Manage Plugins → Available plugins**, search for and install:

- Docker
- Docker Commons
- Docker Pipeline
- Docker API
- docker-build-step

Install without restart.

![Install Docker plugins](images/image25.png)

Go to **Dashboard → Manage Jenkins → Tools**:

![Configure Docker tool](images/image26.png)

Add your DockerHub username and password under **Global Credentials**:

![Add DockerHub credentials](images/image27.png)

Add the following stages to the pipeline script:

```groovy
stage("Docker Build & Push") {
    steps {
        script {
            withDockerRegistry(credentialsId: 'docker-id', toolName: 'docker') {
                sh "docker build -t zomato ."
                sh "docker tag zomato divya009/zomato:latest"
                sh "docker push divya009/zomato:latest"
            }
        }
    }
}

stage("TRIVY") {
    steps {
        sh "trivy image divya009/zomato:latest > trivy.txt"
    }
}
```

When you log in to DockerHub, you'll see the new image has been pushed.

---

## Step 7 — Deploy the Image using Docker

Run the container to confirm the app comes up correctly:

```groovy
stage('Deploy to container') {
    steps {
        sh 'docker run -d --name zomato -p 3000:3000 divya009/zomato:latest'
    }
}
```

**Pipeline stage view:**

![Pipeline stage view](images/image28.png)

**Output:**

![App output 1](images/image29.png)
![App output 2](images/image30.png)

---

## Step 8 — Terminate the AWS EC2 Instances

Once you're done testing, remember to **terminate your EC2 instance(s)** in the AWS console to avoid ongoing charges.

---

## Summary

This pipeline demonstrates a full DevSecOps workflow:

- **CI:** Jenkins pipeline triggered on Git checkout
- **Code quality:** SonarQube static analysis with quality gates
- **Security scanning:** OWASP Dependency-Check + Trivy (filesystem & image scans)
- **CD:** Docker image build, push to DockerHub, and deployment
