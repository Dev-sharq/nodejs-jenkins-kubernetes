# Node.js delivery pipeline

A small Express service makes it easy to trace a build from source to Kubernetes.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

~~~sh
npm install
node app.js
~~~

Open [localhost on port 3000](http://localhost:3000). The root route returns **Hello from DevOps CI/CD pipeline!**

## Follow the build

1. [Jenkinsfile](Jenkinsfile) checks out the main branch, installs dependencies and invokes the test script.
2. [Dockerfile](Dockerfile) defines the image that Jenkins tags with the build number and pushes to Docker Hub.
3. [Deployment](deployment.yaml) and [Service](service.yaml) describe how Kubernetes runs and exposes the application.

Before running Jenkins, review the worker label, registry credentials, image name, cluster and AWS region.
