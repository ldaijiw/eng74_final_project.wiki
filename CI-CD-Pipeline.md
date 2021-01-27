## CI CD Pipeline with Jenkins
- The aim of the CI CD pipeline in this project is to automate the processes of testing as well as the deployment of the application onto the Cloud. The entire pipeline was built by using Jenkins which is a widely used automation server.

- The Jenkins server was configured on a Jenkins Master EC2 instance

- Once Jenkins has been successfully setup on an EC2 instance and is running, navigate to the <Public_IP:8080> of the instance to access the Jenkins Dashboard.
  - Follow the instructions to setup a User account with Jenkins

## CI Job
- The aim of the CI (Continous Integration) within Jenkins is to automate the testing of the code. The developers would usually work on the `development or dev`, once there is a push to this branch, Jenkins would detect this push and test the application code to ensure that the core functionality has not been compromised. 
  - If all of the tests pass (meaning the code is functional), the Jenkins job will then push the changes to the `main` branch on the GitHub repository.

**Instructions**
1. Ensure you have attached a **Webhook** to your GitHub Repository to connect Jenkins to GitHub.

![webook](img/webhook.PNG)

**New Item -> Freestyle Project**
- [x] Discard old builds
  - Days to keep builds : 1 
  - Max# of build : 3 

- [x] -> GitHub project
  - Provide your GitHub Repo URL

- [x] Source Code Management -> Git **(Listen to the development branch)**
  - Provide your SSH Repo link
  - Provide the SSH private Key which should be connected to your Github repo in `Credentials` 
  - Branches to build -> `*/development`

- [x] Build Triggers -> GitHub hook trigger for GITScm polling

- [x] Build
  - Execute Shell -> **Provide code to test your application**
    - e.g. python -m pytest

- [x] Post-build Actions -> Git Publisher
  - [x] Push Only if Build Succeeds
  - Branches
    - Branch to push: `main`
    - Target Remote name: `origin` 

- Now, once there is a push on the `development` branch, Jenkins will test the code and only push to the `main` branch if the tests pass

# CD - 1 -> Building and pushing a Docker image to DockerHub
- CD - 1 listens to the CI job, if the job succeeds (meaning code is functional on the `development` branch), the job will pull code from main branch and build docker images and push the images to a DockerHub repo. This will be done by code written in a `Jenkinsfile`

```go
node {
    def app

    stage('Clone repository') {
        /* Let's make sure we have the repository cloned to our workspace */

        checkout scm
    }

    stage('Build image') {
        /* This builds the actual image; synonymous to
         * docker build on the command line */

        app = docker.build("amaanhub/eng74_final_project")
    }

    stage('Push image') {
        /* Finally, we'll push the image with two tags:
         * First, the incremental build number from Jenkins
         * Second, the 'latest' tag.
         * Pushing multiple tags is cheap, as all the layers are reused. */
        docker.withRegistry('https://registry.hub.docker.com', 'dockerhub_id') {
            app.push("${env.BUILD_NUMBER}")
            app.push("latest")
        }
    }
    
    stage('Remove local images') {
        sh"docker system prune -af"
   }
}
```
- Ensure you have created a DockerHub repo for this project

**New Item - Pipeline**
- [x] Discard old builds
  - Days to keep builds : 1 
  - Max# of build : 3 

- [x] -> GitHub project
  - Provide your GitHub Repo URL

- [x] Build after other projects are built
  - Projects to watch -> CI 
    - [x] Trigger only if build is stable

- [x] Build Triggers -> GitHub hook trigger for GITScm polling

- Pipeline
  - Pipeline script from SCM, Git
  - Repositories
    - Provide your SSH repo link and credentials
    - Branches to build -> `*/main`
  - Script Path -> `Jenkinsfile`

- Now, once the code passes the necessary tests and pushes to `main` branch, this job will build the docker image and push it to the DockerHub repo. 


# CDE - 2
- This CD job will be able to deploy an updated version of the app onto AWS manually from Jenkins. It will SSH into the `Live` EC2 instance, pull the newly created Docker Image and run the image to setup the app on any desired port, this should now be visible on the `Public IP:port` of the `Live` instance

**New Item -> Freestyle Project**
- [x] Discard old builds
  - Days to keep builds : 1 
  - Max# of build : 3 

- [x] Use secret text(s) or file(s)
  - SSH User Private Key -> Provide AWS Key in a variable of your choice
    - e.g. `AWS_ACCESS_KEY`

- [x] Build
  - Execute Shell:
```shell
ssh -o "StrictHostKeyChecking=no" -i $AWS_ACCESS_KEY ubuntu@52.208.209.192<<EOF
docker stop App
docker system prune -af # Cleans system of any images
docker pull amaanhub/eng74_final_project # (DockerHub Repo details)
systemctl restart docker
docker run -d --name App -p 80:5000 amaanhub/eng74_final_project # Runs the image on localhost
EOF
```

- Now if the instances have been correctly configured and the application passes all the tests, once there is a push to the `dev` branch, the CI CD pipeline should proceed, which builds the Docker image and pushes the latest version to a DockerHub repo
  - CDE can then be initialised manually to access the `Live` instance and deploy the application by pulling the latest version from the DockerHub repository.