Welcome to the osx-scripts wiki!

## Prerequisites:

1. Install` oc commands` by downloading the executables from [here](https://github.com/openshift/origin/releases)
2. Must have credentials for OpenShift. (Kaizen credentials also work for [Mass OpenShift](https://openshift.massopen.cloud/))

## Steps to spin Spark clusters.
1. Open your terminal.

2. Login into [Mass OpenShift](https://openshift.massopen.cloud/) cluster through oc
`oc login https://openshift.massopen.cloud -u <your-username>`

`$ oc login https://openshift.massopen.cloud/ -u singh.p@husky.neu.edu`

`Authentication required for https://openshift.massopen.cloud:443 (openshift)`

`Username: <your-username>`

`Password: `

`Login successful.`


`You don't have any projects. You can try to create a new project, by running`

    `oc new-project <projectname>`

3. Create a new project
`oc new-project <project-name>`

4. install all the Oshinko resources into your project
`oc create -f https://radanalytics.io/resources.yaml`

`serviceaccount "oshinko" created`
`rolebinding "oshinko-edit" created`
`template "oshinko-pyspark-build-dc" created`
`template "oshinko-java-spark-build-dc" created`
`template "oshinko-scala-spark-build-dc" created`
`template "oshinko-webui-secure" created`
`template "oshinko-webui" created`
