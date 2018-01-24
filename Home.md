Welcome to the osx-scripts wiki!

# Prerequisites:

### 1. Install` oc commands` by downloading the executables from [here](https://github.com/openshift/origin/releases)
The OpenShift Enterprise CLI exposes commands for managing your applications, as well as lower level tools to interact with each component of your system

### 2. Must have credentials for OpenShift. (Kaizen credentials also work for [Mass OpenShift](https://openshift.massopen.cloud/))

### 3. What is Oshinko?
The Oshinko project covers several individual applications which all focus on the goal of deploying and managing Apache Spark clusters on Red Hat OpenShift and OpenShift Origin.

With the Oshinko family of applications you can create, scale, and destroy Apache Spark clusters. These clusters can then be used by your applications within an OpenShift project by providing a simple connection URL to the cluster. There are multiple paths to achieving this: browser based graphical interface, command line tool, and a RESTful server.

To begin your exploration, it is recommend starting with the oshinko-webui application. However this is completely optional. You can manage Spark instances directly from OpenShift Console. The oshinko-webui is a self-contained deployment of the Oshinko technologies. An OpenShift user can deploy the oshinko-webui container into their project and then access the server with a web browser. Through the browser interface you will be able to manage Apache Spark clusters within your project.

Another important part of Oshinko to highlight is the oshinko-s2i repository and associated images which implement the source-to-image workflow for Apache Spark based applications. These images enable you to create full applications that can be built, deployed and upgraded directly from a source repository.

# Steps to spin Spark clusters.
### 1. Open your terminal.

### 2. Login into [Mass OpenShift](https://openshift.massopen.cloud/) cluster through oc
`oc login https://openshift.massopen.cloud -u <your-username>`

`$ oc login https://openshift.massopen.cloud/ -u singh.p@husky.neu.edu`

`Authentication required for https://openshift.massopen.cloud:443 (openshift)`

`Username: <your-username>`

`Password: `

`Login successful.`


`You don't have any projects. You can try to create a new project, by running`

    `oc new-project <projectname>`

### 3. Create a new project
`oc new-project <project-name>`

### 4. install all the Oshinko resources into your project.
This creates the latest versions of the Oshinko S2I (source-to-image) templates and the Oshinko Web UI application, as well as a ServiceAccount and RoleBinding needed for creation and management of Apache Spark clusters.


`oc create -f https://radanalytics.io/resources.yaml`

`serviceaccount "oshinko" created`

`rolebinding "oshinko-edit" created`

`template "oshinko-pyspark-build-dc" created`

`template "oshinko-java-spark-build-dc" created`

`template "oshinko-scala-spark-build-dc" created`

`template "oshinko-webui-secure" created`

`template "oshinko-webui" created`


### 5. Start the Oshinko Web UI application by running `oc new-app --template=oshinko-webui` on the terminal.

This is optional. We can definitely do without oshinko webui and rest api as we can manage Spark instance directly from OpenShift console. (I recommend to skip this step)

`$ oc new-app --template=oshinko-webui`

`--> Deploying template "winemap-namespace/oshinko-webui" to project winemap-namespace`


     `* With parameters:`

        `* SPARK_DEFAULT=`

        `* OSHINKO_WEB_NAME=oshinko-web`

        `* OSHINKO_WEB_IMAGE=radanalyticsio/oshinko-webui:stable`

        `* OSHINKO_WEB_ROUTE_HOSTNAME=`

        `* OSHINKO_REFRESH_INTERVAL=5`

### 6. At this point you can go to your OpenShift Console , at https://openshift.massopen.cloud/console/ explore the Oshinko Web UI (again optional).



# Spinning clusters.

Before starting this step, there are a few prerequisites which are necessary to ensure you have the proper tools and resources to complete the work.

Access to an OpenShift cluster (which is https://openshift.massopen.cloud)

A terminal with the oc command available

A new project in OpenShift to store your work. (You created this in step 3 above).  

The Oshinko templates available in your project. (Step 4)

An editor to work on your source files

An online space for a Git repository to store your code, such as GitHub or BitBucket

With these in place you are ready to begin creating your microservice.

# Building SparkPi in Python with Flask

These instructions will help you to create a SparkPi microservice using the Python language and the Flask framework.

### 1. Create the application source file
This application is relatively compact and will only need a single source file for the implementation we have chosen. By default, the Python language source-to-image builder will look for a file named app.py in the root of your repository as the entry point for the application. This can be modified by passing a parameter to the build command, but for now let’s keep things simple and create this file.

Fork this project https://github.com/husky-parul/sparkpi.git

### 2. Add dependencies
There is one additional file that we will need to make our application work. If you are familiar with Python dependency management then you may have seen requirements.txt files before. This file is used by the source-to-image builder to install any extra dependencies we may need. Since we are using Flask for our HTTP framework, and it is not part of Python’s default packages, we will need to install it through this file.

Create a file named requirements.txt in the root of your project and add the following contents. This line will ensure that the proper version of Flask is installed into our application image. (It's already present in the git repo you forked.)

### 3. Commit your code
The last step before we can build and run our application is to check in the files and push them to your repository. If you have followed the setup instructions and cloned your repository from an upstream of your creation, this should be as simple as running the following commands:

`git add .`
`git commit -m "add initial files"`
`git push`

Make sure to note the location of your remote repository as you will need it in the next step.

4. Build and run the application

Now that all your files have been created, checked in and pushed to your online repository you are ready to command OpenShift to build and run your application. The following command will start the process, you can see that we are telling OpenShift to use the oshinko-pyspark-build-dc template for our application. This template contains the necessary components to invoke the Oshinko source-to-image builder. We also give our application a name and tell the builder where to find our source code. Issue the following command, making sure to enter your repository location for the **GIT_URI parameter**:


`$ oc new-app --template oshinko-pyspark-build-dc -p APPLICATION_NAME=sparkpi -p GIT_URI=YOUR_REPOSITORY_URI_HERE `
`

     --> Deploying template "pi/oshinko-pyspark-build-dc" to project pi

     PySpark
     ---------
     Create a buildconfig, imagestream and deploymentconfig using source-to-image and pyspark source hosted in git


     * With parameters:
        * Application Name=sparkpi
        * Git Repository URL=https://github.com/radanalyticsio/tutorial-sparkpi-python-flask.git
        * Application Arguments=
        * spark-submit Options=
        * Git Reference=
        * OSHINKO_CLUSTER_NAME=
        * OSHINKO_NAMED_CONFIG=
        * OSHINKO_SPARK_DRIVER_CONFIG=
        * OSHINKO_DEL_CLUSTER=true
        * APP_FILE=

       --> Creating resources ...

       `imagestream "sparkpi" created

        buildconfig "sparkpi" created

        deploymentconfig "sparkpi" created

        service "sparkpi" created
        
        --> Success

        Build scheduled, use 'oc logs -f bc/sparkpi' to track its progress.
        Run 'oc status' to view your app.`

5. Your application is now being built on OpenShift!

A common task when building and running applications on OpenShift is to monitor the logs. You can even see a suggestion at the bottom of the oc new-app command output that suggests we run oc logs -f bc/sparkpi. Running this command will follow(-f) the BuildConfig(bc) for your application sparkpi. When you run that command you should see something that begins like this:

` $ oc logs -f bc/sparkpi

    Cloning "https://github.com/radanalyticsio/tutorial-sparkpi-python-flask.git" ...
        Commit: c8dbb96247c51ea8f13a7dfcf38fc37221378bbe (convert range to xrange)
        Author: Michael McCune <msm@redhat.com>
        Date:   Thu Aug 24 10:48:19 2017 -0400
    Pulling image "radanalyticsio/radanalytics-pyspark" ...
       ---> Installing application source ...
        ---> Installing dependencies ...
    You are using pip version 7.1.0, however version 9.0.1 is available.
    You should consider upgrading via the 'pip install --upgrade pip' command.
    Collecting Flask==0.12.1 (from -r requirements.txt (line 1))
    ...`



useful links:  https://radanalytics.io/get-started
https://elmiko.github.io/2016/11/16/spark-on-openshift-with-oshinko.html
https://docs.openshift.com/container-platform/3.3/admin_solutions/user_role_mgmt.html#view-roles-users-cluster

