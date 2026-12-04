# Online-Library-Application

Step-1 :- Launch 1 instance for MANAGER & 2 instances for WORKERS & 1 instance for jenkins to create cluster with below features.

1.Jenkins AMI = Amazon Linux Kernel 6.1, Instance type = c7i-flex.large, EBS = 18 GB, Security Groups=SSH,8080.

2.MANAGER AMI = Amazon Linux Kernel 6.1, Instance type = c7i-flex.large, EBS = 18 GB, Security Groups=SSH,All Traffic.

3.WORKERS AMI = Amazon Linux Kernel 6.1, Instance type = t3.micro, EBS = 18 GB, Security Groups=SSH,All Traffic.

<img width="1124" height="283" alt="image" src="https://github.com/user-attachments/assets/e09481f0-0a7c-4fe4-a1a5-0c2a101ec388" />


Step-2 :- Set hostnames to all instances for identification using below command.

hostnamectl set-hostname "server-name"

Step-3 :- Setup all the tools on their respective servers.

**1.Jenkins Setup Using below commands**

yum install java-21-amazon-corretto -y

java -version

sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/rpm/jenkins.repo

yum install jenkins -y

systemctl status jenkins

systemctl start jenkins

systemctl status jenkins

**2.Install the java & git in the MANAGER instance using below commands.**

yum install java-21-amazon-corretto -y

yum install git -y

Step-4 :- To run the jenkins pipeline in MANAGER instance we need to make a master-slave connection.

Go to the manage jenkins select Nodes and click on new node and provide node name, Number of executors, root directory is /home/ec2-user/jenkins/ , Label Name & select 2nd option in usage & select Launch Method as Launch agents via SSH and provide HOST private IP and add credentials select kind as SSH Username with private key and select credentials and give Host Key verification Strategy and click on save and check the connection.

<img width="1365" height="436" alt="image" src="https://github.com/user-attachments/assets/35922047-aaa9-4fef-8482-46ebc1b4e0a4" />

Step-5 :- **Docker installation & Cluster Setup**

Install the docker in Jenkins, Master, Worker-1 and Worker-2 servers and start the service using below command.

yum install docker -y && systemctl start docker

**Cluster Setup**

Run the command in manager instance

docker swarm init

Copy the docker swarm token & Paste in the worker instances

Step-6 :- Setup the sonarqube using sonar image and run the container in the Jenkins instance using below command.

docker run -itd --name sonar -p 1234:9000 sonarqube:lts-community

Access the sonarqube and select manually and enter Project Name and click on jenkins , GitHub, Configure Analysis and continue and select Maven it will generate script.

<img width="1365" height="234" alt="image" src="https://github.com/user-attachments/assets/efb0f8b3-897c-4573-a2c2-1521a7c0eae3" />

<img width="1365" height="349" alt="image" src="https://github.com/user-attachments/assets/816aa3b1-9e71-44e4-a3f4-746910f6da62" />

<img width="1365" height="432" alt="image" src="https://github.com/user-attachments/assets/ae5d75a8-353e-4819-b6bd-1ecb65f7272c" />

<img width="1365" height="433" alt="image" src="https://github.com/user-attachments/assets/b0cbbd4c-881a-413a-a81d-3c20e1b41039" />

<img width="1365" height="549" alt="image" src="https://github.com/user-attachments/assets/7002ff74-dbe8-4981-9fd1-134ee466ed5b" />

Step-7 :- Install Sonarqube scanner plugin in jenkins & Integrate sonarqube with the jenkins.

1.Go to manage jenkins >> System >> and search for SonarQube severs Name: mysonar

<img width="1365" height="568" alt="image" src="https://github.com/user-attachments/assets/7d95053e-bf75-4b66-833c-05ceac465b5c" />

2.For credentials, click on add

kind: secret text

<img width="552" height="601" alt="image" src="https://github.com/user-attachments/assets/eb34f541-5e52-4e09-8c07-d80684a66368" />

3.Now it will ask the secret. To get the secret go to that sonarqube dashboard and select your profilenand click on My Account and Go to security tab and Enter any token-name and click on Generate.

<img width="1365" height="241" alt="image" src="https://github.com/user-attachments/assets/2979fc4c-b965-40bb-9b2c-4e046628e1d5" />

<img width="1365" height="152" alt="image" src="https://github.com/user-attachments/assets/0e501865-4cb4-4346-8a97-a5d69ac05596" />

<img width="1005" height="411" alt="image" src="https://github.com/user-attachments/assets/886d4c57-7b50-435a-afd8-2a1a651ea46f" />

4.copy the token and paste it in credentials tab in jenkins

<img width="554" height="507" alt="image" src="https://github.com/user-attachments/assets/72c4149b-2d26-4bab-a7fe-a0ccb15f8978" />

5.Now click on add and select the credentials and click on save.

<img width="1365" height="632" alt="image" src="https://github.com/user-attachments/assets/b3c9c8bf-0b2b-474c-b4bf-33a4db3491c0" />

6.Now navigate to manage jenkins >> tools and integrate SonarQube tool.

<img width="1365" height="636" alt="image" src="https://github.com/user-attachments/assets/55342315-821a-4bca-aab7-840077325e2c" />

7.After adding SonarQube tool, just click on save.

Step-8 :- Create a job and enter pipeline name and select pipeline style and Write pipeline script in the pipeline.

<img width="1363" height="631" alt="image" src="https://github.com/user-attachments/assets/2a54180c-4875-4ebd-a883-08b341507f2a" />

1.Write pipeline script in the pipeline as like below to get code from git to pipeline.

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/0a5dfc3c-7bfc-4aec-8d86-3c99b35cbb7b" />

2.In the stage-2 we need to integrate sonarqube generated script into the jenkins pipeline script and before that we need to install sonarqube scanner plugin in jenkins.

<img width="1365" height="633" alt="image" src="https://github.com/user-attachments/assets/f90961fa-a5c8-47c8-af17-cf3da24c124b" />

3.Copy the script commands from the sonarqube project and paste in the CQA stage as like below.

<img width="1365" height="336" alt="image" src="https://github.com/user-attachments/assets/9f45e116-5cf4-4b4c-bdb9-680914590fc0" />

4.In the stage-3 Integrate the script to build the images into the pipeline script.

<img width="1365" height="353" alt="image" src="https://github.com/user-attachments/assets/fda0799d-b9ad-4812-bb11-cdfade54a359" />

After integrating the script click on save and build the pipeline. At the build stage we will get pipeline failure and click on logs in the pipeline stageview. In the logs it will show the permission denied error to the "/var/run/docker.sock" path.

<img width="1365" height="192" alt="image" src="https://github.com/user-attachments/assets/bc7ed314-499b-488c-baa2-ef0c3aae7225" />

To fix this give full permissions to the "/var/run/docker.sock" path in the master server using below command and build the pipeline will get success.

chmod 777 /var/run/docker.sock

5. Install the trivy tool on master server to scan the images for to get vulnerabilities present in the images using below command.

curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin

Post installation integrate the script to the pipeline to scan the images at the stage-4.

<img width="1365" height="287" alt="image" src="https://github.com/user-attachments/assets/db19bbc6-493b-4575-93cb-33618e104573" />

6. At the stage-5 after scanning the images if there is no vulnerabilities integrate the docker tag commands to the pipeline script to push images into the dockerhub at the Tag stage.

<img width="1362" height="293" alt="image" src="https://github.com/user-attachments/assets/eab19909-36f7-4f73-b910-79631f28f521" />

7. At the stage-6 after image tagging integrate docker push commands to the pipeline script to push the images into docker registry.

<img width="1365" height="489" alt="image" src="https://github.com/user-attachments/assets/417e073f-f155-4bdd-93a1-d72cd646b4dc" />

8. At the stage-7 integrate a docker stack deploy command into pipeline script to deploy the application using docker stack compose file.

<img width="786" height="150" alt="image" src="https://github.com/user-attachments/assets/6960ea67-d08d-4fbb-a533-ff93be7ff8a0" />

9. After completeing all stages integrate the E-mail to get pipeline status notification. Go to the manage jenkins >> Syatem and search for E-mail Notification and in the smtp server fill "smtp.gmail.com".

click on advanced select Use SMTP Authentication and for the Password field go to the email click Profile >> Manage Your Google Account >> Search for App Passwords enter any name and click on generate and copy the password and paste in the jenkins.

<img width="1365" height="307" alt="image" src="https://github.com/user-attachments/assets/f1baa119-460c-4c3d-aff7-7c390092ba73" />

<img width="1341" height="328" alt="image" src="https://github.com/user-attachments/assets/49f6ad18-fc22-431f-8416-681c393c2740" />

Select Use SSL and enter E-mail port number and E-mail address as like below and click on save.

<img width="1365" height="523" alt="image" src="https://github.com/user-attachments/assets/2c8b5b05-0299-4f8f-b066-d6cbd1c34c3d" />


After writing the pipeline script click on build and check the status of the pipeline as like below.

**Pipeline StageView OUTPUT**

<img width="1365" height="641" alt="image" src="https://github.com/user-attachments/assets/d5a40c7d-ede6-41ab-a669-e0093ba72ef6" />

**SONARQUBE OUTPUT**

<img width="1365" height="637" alt="image" src="https://github.com/user-attachments/assets/ac4de9f3-8ef6-42e4-a54f-810949b81cb9" />

**DOCKERHUB OUTPUT**

<img width="1365" height="637" alt="image" src="https://github.com/user-attachments/assets/bcc221ec-ab51-4ee7-8b58-19991d9e5b60" />

**E-mail OUTPUT**

<img width="1365" height="456" alt="image" src="https://github.com/user-attachments/assets/5bfd9494-e107-459d-a3df-0a5036d96215" />

**DOCKER STACK OUTPUTS**

**Worker-1**

<img width="1365" height="684" alt="image" src="https://github.com/user-attachments/assets/82351e3c-7b18-407d-b15c-33f46ad12202" />


**Worker-2**

<img width="1365" height="683" alt="image" src="https://github.com/user-attachments/assets/a8356c6a-557e-498d-ac5f-a96a0d7b35df" />


Step-9 :- But in real time we will not use master server to access the application we will use only worker servers to access the application for that we will use Load Balancer.

1. Before creating Load Balancer first we need to create Target Groups to group the all worker servers.

2. Go to AWS Dashboard >> Load Balancers >> Target Groups click on create target group.

<img width="1365" height="633" alt="image" src="https://github.com/user-attachments/assets/eb94a9b2-ad98-4c5c-be27-5d283695c6e4" />

3. Select instances and give target group name and application port number as 5000 and click on next and select instances to route the traffic and click on including as pending below after that click on next and create target group.

<img width="1365" height="635" alt="image" src="https://github.com/user-attachments/assets/0f9cf1dc-50e2-4519-8c64-07b512db64fc" />

<img width="1365" height="585" alt="image" src="https://github.com/user-attachments/assets/61655732-5d61-400a-bcda-4e5839f7ef69" />

<img width="1365" height="607" alt="image" src="https://github.com/user-attachments/assets/fc9dc653-f8d3-40bd-8734-180394619a17" />

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/9984d0d9-f8ec-4f79-84d8-d14527321a2d" />

4. After that create Load Balancer and attach target group to the Load Balancer.

5. Click on Load Balancer >> Create Load Balancer >> Select Application Load Balancer and give Load Balancer Name and select servers availability zones and select server security groups and target group and click on create load Balancer.

<img width="1365" height="265" alt="image" src="https://github.com/user-attachments/assets/b11f57a5-6619-4f5a-8240-8d7f5cd40033" />

<img width="1365" height="637" alt="image" src="https://github.com/user-attachments/assets/fe238c86-83d6-424a-a440-05a653ec74fd" />

<img width="1365" height="610" alt="image" src="https://github.com/user-attachments/assets/fbb3e4cc-9042-491d-84ba-8b499427dace" />

<img width="1365" height="573" alt="image" src="https://github.com/user-attachments/assets/e58fa17a-42cd-4828-a856-34c0f5a283f3" />

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/47786c42-eb7d-40bf-95fe-6367812c1566" />

<img width="1365" height="639" alt="image" src="https://github.com/user-attachments/assets/d3d88936-3986-47e9-aa35-7764ecccb85a" />

6. Copy the DNS name and and access the application using chrome browser.

<img width="1365" height="681" alt="image" src="https://github.com/user-attachments/assets/3161a997-5078-4223-ab84-38289bf69fcf" />

7. To change DNS to the Load Balancer first purchase DNS from below platforms.

godaddy
hostinger
name cheaper
bigrock
aws----->route53

8. After purchasing go to the AWS Dashboard search Route 53 and click on Hosted Zones >> Create hosted zone >> Fill Domain Name and select Public hosted zone and click on create.

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/58c9588e-922e-4b99-8ffa-83b31a25be9f" />

<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/89a0b7f3-7964-445a-bab0-fec81e6e7829" />

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/9019b3bc-aafa-42e9-93b8-555f4be51c76" />

9. After that need to create record for that Hosted Zone.

Click on create record >> select Alias Name , Region and Load Balancer and click on create records.

<img width="1364" height="641" alt="image" src="https://github.com/user-attachments/assets/81c0b849-6176-4213-a331-6a8fd0433a68" />

<img width="1365" height="638" alt="image" src="https://github.com/user-attachments/assets/5d993aa1-bd63-45e4-82a2-7d0f629e9d43" />

10. After record creation we need to update Name Servers. To update NS select NS and copy Name Servers.

<img width="1365" height="638" alt="image" src="https://github.com/user-attachments/assets/a2032fb3-2a9c-4db3-99cd-9c66ca35964a" />

11. Go to BigRock open DNS and click on update Name Servers & DNS and paste all Name Servers and click on Update and access the application with new DNS name.

<img width="1711" height="1080" alt="image" src="https://github.com/user-attachments/assets/8c3f4d54-fca1-4c76-b17d-d6913c8eab01" />

<img width="1703" height="1080" alt="image" src="https://github.com/user-attachments/assets/1bcd8fb7-8efd-4427-97fc-2ecb8cb069dc" />


**DOCKER COMPOSE FILE**

---

services:

  db:
  
    image: mohan630271/libraryproject:dbimage
    deploy:
      replicas: 1
    ports:
      - "3306:3306"

  auth_service:
  
    image: mohan630271/libraryproject:authimage
    deploy:
      replicas: 1
    ports:
      - "5001:5001"
    depends_on:
      - db
    

  book_service:
  
    image: mohan630271/libraryproject:bookimage
    deploy:
      replicas: 1
    ports:
      - "5002:5002"
    depends_on:
      - db
      
  borrow_service:
  
    image: mohan630271/libraryproject:borrowimage
    deploy:
      replicas: 1
    ports:
      - "5003:5003"
    depends_on:
      - db

  frontend:
  
    image: mohan630271/libraryproject:appimage
    deploy:
      replicas: 1
    ports:
      - "5000:5000"
    depends_on:
      - auth_service
      - book_service
      - borrow_service


**PIPELINE CODE**

pipeline {

    agent {    
        node { 
            label 'prod'           
        }      
    }   
    environment {
        scannerHome = tool 'mysonar'  
    }   
    stages {
        stage ("Code") {
            steps {
                git "https://github.com/ramramu8387/python-code-library-app.git"
            }
        }
        stage ("CQA") {
            steps {
                withSonarQubeEnv('mysonar') {
                    sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=myproject"
                }
            }
        }
        stage ("Build") {
            steps {
                sh '''
                    docker build -t dbimage database/
                    docker build -t authimage auth/
                    docker build -t bookimage book/
                    docker build -t borrowimage borrow/
                    docker build -t appimage .
                '''
            }
        }
        stage ("Scan") {
            steps {
                sh 'trivy image dbimage'
                sh 'trivy image authimage'
                sh 'trivy image bookimage'
                sh 'trivy image borrowimage'
                sh 'trivy image appimage'
            }
        }
        stage ("Tag") {
            steps {
                sh 'docker tag dbimage mohan630271/libraryproject:dbimage'
                sh 'docker tag authimage mohan630271/libraryproject:authimage'
                sh 'docker tag bookimage mohan630271/libraryproject:bookimage'
                sh 'docker tag borrowimage mohan630271/libraryproject:borrowimage'
                sh 'docker tag appimage mohan630271/libraryproject:appimage'
            }
        }
        stage ("Registry") {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push mohan630271/libraryproject:dbimage'
                        sh 'docker push mohan630271/libraryproject:authimage'
                        sh 'docker push mohan630271/libraryproject:bookimage'
                        sh 'docker push mohan630271/libraryproject:borrowimage'
                        sh 'docker push mohan630271/libraryproject:appimage'
                    }
                }
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker stack deploy libraryapp --compose-file=compose.yml'
            }
        }
    }
}

