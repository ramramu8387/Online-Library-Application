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

After writing the pipeline script click on build and check the status of the pipeline as like below.

<img width="1365" height="641" alt="image" src="https://github.com/user-attachments/assets/d5a40c7d-ede6-41ab-a669-e0093ba72ef6" />

Step-9 :- In real time we will not use master server to access the application we will use only worker servers to access the application for that we will use Load Balancer.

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











