# Install Jenkins

Note that Jenkins has already been installed on `river`. If you just want to configure one of our GitHub projects to use our installation of Jenkins, jump directly to the "Job Configuration" step. There should be a global credential available that you could use. If it gives you any problem go back to  "Create global credential" to create a new one.

## Create and run the Docker container

1- Download the Jenkins image, create a Docker container and run it in the background:

`docker run --name jenkins -d -p 8090:8080  jenkins/jenkins:lts `
* `--name`: give a custom name to the container
* `-d`: run the container in the background ("detached")
* `-p 8090:8080`: maps the 8090 port on the host to the 8080 port on the container

2- Access the container's shell to install additional software (e.g. _sbt_) and retrieve the initialAdminPassword that will be needed to configure Jenkins:

`docker exec -u 0 -it jenkins bash`
* `-u 0`: access as root
* `-it jenkins`: use the container created in the previous step

3- The image _jenkins/jenkins:lts_ is built on Ubuntu. Additional software can be installed through _apt-get_. For example, to install _sbt_:

```
apg-get update
apt-get install apt-transport-https
echo "deb https://dl.bintray.com/sbt/debian /" | tee -a /etc/apt/sources.list.d/sbt.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
apt-get update
apt-get install sbt
```

4- Before exiting the container's shell, print and copy the _initialAdminPassword_:

```
cat /var/jenkins_home/secrets/initialAdminPassword 
exit
```

## Post-Installation setup

1- Browse to _http://jenkins.cs.arizona.edu:8090_. The **Unlock Jenkins** page will open and ask for the _initialAdminPassword_. Paste it and click **Continue**.

2- Install the suggested plugins

3- Create the admin user.

# Integrate with GitHub

## Plugin configuration

1- Click **Manage Jenkins** in the left menu on Jenkins home page. Click **Configure System**.

2- In **GitHub** section click **Advanced** and select _Convert Login and Password to token_ in **Manage Additional GitHub Actions**.

Select _From login and password_:
* **GitHub API URL** = https://api.github.com
* **Login** = _valid github user_
* **Password** = _valid github password_

Click **Create token credentials**.

3- In **GitHub section** select _Github Server_ in **Github Server**.
* **API URL** = https://api.github.com
* **Credential** = select the generated token credential

Click *Test connection*. It should return a message that saying the credential has been verified.

Switch on **Manage hooks** for automatic mode.

Click **Advanced** again and in _Override Hook URL_ section switch on _Specify another hook URL for GitHub configuration_ and write http://jenkins.cs.arizona.edu:8090/github-webhook/ in the text-box.

Click **Save**.

## Create global credential

1- Click **Credentials** in the left menu on Jenkins home page.

2- Click on the Global credentials domain.

3- Click **Add Credential** in the left menu.

* **Kind** = Username with password
* **Username** = _valid gihthub user name_
* **Password** = _valid gihthub password or personal API Token_

4- Click **OK**.


## Job Configuration

1- Click **New Item** on Jenkins home page. Enter a name for the job, select **Mutibranch Pipeline** and click **OK**.

2- In **Branch Sources** click **Add source** and select **Github**.
* **Credentials** = _global credential_
* **Owner** = clulab
* **Repository** = _repository_

In **Build Configuration**:
* **Mode** =  by Jenkinsfile
* **Script Path** = jenkinsfile (This value assumes that the jenkinsfile is named "jenkinsfile" and is located at the root of the repository)

Click **Save** 

Jenkins will scan the _respository_ in search of jenkinfiles and start a first test if finds any.

3- Check if the webhook has been created in the corresponding GitHub repository. Go to the project's GitHub page and check: Settings -> Webhooks. You should see a new hook that points to `jenkins.cs.arizona.edu`.

## Delete Job

1- On Jenkins home page, click in the job's name

2- Click **Delete Repository** in the left menu and accept.

3- Browse to the github repository -> Settings -> Webhooks. Delete the Jenkins weebhook.

4- To use Travis instead of Jenkins, follow the instructions in https://docs.travis-ci.com/user/tutorial/

## Jenkinsfiles

For a branch to be tested by Jenkins, a file with the name "jenkinsfile" must be added to the root directory. The content of that file should look like the following example:
```
pipeline {
  agent any
    stages {
        stage('Test') {
	      steps {
		  echo "Testing..."
		  sh "sbt ++2.12.4 test"
	      }
        }
    }
}
```
The file above can be used to test the branch using **sbt**.

## AnsiColors

Support for ANSI escape sequences, including colors, in the console output can be added through the **AnsiColor Plugin**:

1- Install the plugin in **Manage Jenkins** -> **Manage Plugins**

2- Add a wrapper in the jenkinsfile:
```
pipeline {
  agent any
    stages {
        stage('Test') {
	      steps {
                  ansiColor('xterm') {
		      echo "Testing..."
		      sh "sbt ++2.12.4 test"
                  }
	      }
        }
    }
}
```