### Using [codefresh](https://codefresh.io/)

* [Sign in or sign up to your github account] (https://github.com). 
* Fork [app demo project](https://github.com/nSoftteco/demo_nodejs_auth.git)
* Sign up or sign in to [codefresh](https://codefresh.io) account using github.
* From the Codefresh console, click the `SERVICES` option on the left.
* Click `ADD SERVICE`.

![image](https://github.com/nSoftteco/demo_nodejs_auth/blob/master/manual/Screenshot%202016-03-05%2013.53.07.png)

* Select [app demo project](https://github.com/nSoftteco/demo_nodejs_auth.git) and then click `NEXT`.
* On the tab `Dockerfile` clik on the `NO, I DON’T HAVE A DOCKERFILE`.
* Choose the Node.js template Dockerfile.

![image](/)

Next three steps are optional. You can skip them by clicking on the `CREATE` button.
* Click `NEXT`.
* On the tab `Customize` you can changed default Dockerfile and click `NEXT`.
* On the tab `Test` you can specify optional bash script will be run to test your code and click `CREATE`.

* Review the results and click Close & Build.
![image](/)

* Click `BUILDS` on the left, in the sidebar navigation.
* Click on the rocket icon to launch your newly built image in a container.

![image](/)

* Demo application isn't launched. But don't worry:) Follow the next steps to fix it.

* Click on your avatar in the upper right corner to pull down the menu.
* Click `ACCOUNT MANAGEMENT` to access your account settings.
* Click `INTEGRATION`.

![image](/)

* Activate docker hub integration.
* If you don't have a docker hub account, you can create it from [here](https://hub.docker.com/). 
* Then enter your Docker Hub username and password in the fields of docker hub integration with codefresh.

![image](/)

* Back to `BUILDS` on the left, in the sidebar navigation.

![image](/)

* Click on the (gear icon) for your new Service. You will see screen `Pipelines`

![image](/)

* Click `Push to Docker Registry` and then click Docker Hub.
* Click `SAVE`
* Click COMPOSITIONS on the left, in the sidebar navigation.
* Click ADD NEW COMPOSITION.

![image](/)

* Enter name for new composition
* Click the `+` icon to add a service to the composition.

![image](/)

* Select the your service from the `Pre-configured service` option.
* Click ADD.
* Click the `+` icon to add another service to the composition.
* Choose `Pre-built image`.
* Type mongo into the field.
* Click ADD.

![image](/)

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

* Click SAVE.
* Click the rocket icon to LAUNCH your composition.

![image](/)
