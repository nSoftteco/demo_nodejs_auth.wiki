### [Codefresh](https://codefresh.io/)

* [Sign in or sign up to your github account] (https://github.com). 
* Fork [demo_nodejs_auth project](https://github.com/nSoftteco/demo_nodejs_auth.git) to your github account.
* Sign up or sign in to [codefresh](https://codefresh.io) account using github.
* From the Codefresh console, click the `SERVICES` option on the left.
* Click `ADD SERVICE`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2013.53.07.png)

* Select [app demo project](https://github.com/nSoftteco/demo_nodejs_auth.git) and then click `NEXT`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2013.55.23.png)

* On the tab `Dockerfile` clik on the `NO, I DON’T HAVE A DOCKERFILE`and choose the `Node.js`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2013.55.43.png)

Three next steps are optional. You can skip them by clicking on the `CREATE` button during the previous step.
* Click `NEXT`.
* On the tab `Customize` you can change default Dockerfile and click `NEXT`.
* On the tab `Test` you can specify optional bash script. This script will be run to test your code. Then click `CREATE`.

* Review the results and click `Close & Build`.
![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2013.59.51.png)

* Click `BUILDS` on the left, in the sidebar navigation.
* Click on the rocket icon to launch your newly built image in a container.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.02.37.png)

* Demo application isn't launched. But don't worry:) Follow the next steps to fix it.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.04.01.png)

* Click on your avatar in the upper right corner to pull down the menu and go to `ACCOUNT MANAGEMENT` to access your account settings.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.06.45.png)

* Click `INTEGRATION`and activate the docker hub integration.
* If you don't have a docker hub account, you can create it from [here](https://hub.docker.com/). 
* Then enter your Docker Hub username and password in the fields to docker hub integration with codefresh and click `SAVE`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.20.15.png)

* Back to `BUILDS` on the left, in the sidebar navigation and click on the gear icon for your new Service.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.22.37.png)

* You will see screen `Pipelines`

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.25.25.png)

* Click `Push to Docker Registry` and then click Docker Hub and click `SAVE`

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.24.19.png)

* Click COMPOSITIONS on the left, in the sidebar navigation click `ADD NEW COMPOSITION`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.26.03.png)

* Enter name for a new composition and click the `+` icon to add a service to the composition.
* Select your service from the `Pre-configured service` option and click `ADD`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.27.04.png)

* Click the `+` icon to add another service to the composition and choose `Pre-built image`.
* Type mongo into the field and click `ADD`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.29.47.png)

* Add a links line with the value of mongo.
    Your composition will look like the one below:
```
YOUR_COMPOSITION_NAME:
  image: YOUR_DOCKER_HUB_USERNAME/YOUR_DOCKER_HUB_REPO:master
  ports:
    - 5000
  links:
    - mongo
mongo:
  image: mongo

```
* Click `SAVE` button.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.36.20.png)

* Click the rocket icon to LAUNCH your composition.
* Click on generated link to see demo_nodejs_auth application.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2014.36.06.png)

