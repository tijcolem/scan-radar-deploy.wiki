## Continuous Integration ##

There are many competing Continuous Integration / Continuous Deployment platforms available for software developers and project managers to choose from such as [Jenkins](https://jenkins.io/), [Travis](https://travis-ci.com/), [CircleCI](https://circleci.com/), [Appveyor](https://www.appveyor.com/), and while most of these offer similar functionalities, they differ slightly and each has a different workflow that is unique. This essay discusses Travis at a high level and takes a look at a specific use case of using Travis with a Python [Flask](https://flask.palletsprojects.com/en/1.1.x/) web-application and Python-based build and test framework [Tox](https://tox.readthedocs.io/en/latest/) 

## Travis CI Overview ## 
[Travis CI](https://travis-ci.com/) is a cloud-based CI/CD platform service that allows flexible environment and build setups while providing many out-of-the-box features such as GitHub integration, 20+ programming languages, container-based workflows, env variable encryption, built in-services such as databases and queuing, etc. All of these features make it simpler to configure jobs, especially when Travis already has many of the dependencies needed to support your project. 

Most CI/CD platforms aim to accomplish the same tasks - which is to automate the build/compile, test and deploy stages of software development.  By leveraging a good CI/CD platform such as Travis, software developers can focus more of their time on adding new features and/or fixing bugs versus spending time on building, running tests manually and deploying code. 

## Travis Integration ##

Travis can easily integrate with many of the popular source control services such as [GitHub](https://github.com/), [BitBucket](https://bitbucket.org/product). Setting up the integration is easy and can be done by following a few steps:   https://docs.travis-ci.com/user/tutorial/#to-get-started-with-travis-ci-using-github

## Travis Workflow ##

One common pattern to run CI/CD jobs when a Pull Requests (PR) is opened to a specific target branch. This action will trigger CI/CD system automatically to start it’s job and then merging in the PR to the target branch. This allows software developers insight into whether the PR will break the code or not before merging it into the code base. Travis can do enable this feature out of the box and can expanded upon if project owners wish to restrict jobs to run on various types of branches. 

In addition to Pull Requests, another common pattern is to configure jobs to run based on commits to the mainlines branches (e.g. develop, master), that will trigger a CI/CD jobs to run through the build/test which is then usually followed by deployment process that pushes your code to a develop or production server. 

## Travis Jobs ##

To define and run Travis with your software project, you need to define a special file `.travis.yml` and include it in your root directory of git repository.  Here is a very basic example of .travis file structure.

```
language: python
jobs:
  include:
  - name: "3.7 unit test"
    python: "3.7"
    env: TEST_SUITE=3_7_unit_test
script: ./test.py $TEST_SUITE
```

As en example, when you integrate Travis with say GitHub, it will look for this exact `.travis.yml` file and then run the CI/CD jobs based on the definitions in that file. See a more in-depth example below for how this works in practice. 

## tox ##

Tox is a Python-based testing framework that is a cli which has many supported features. At a high-level, tox allows a way to manage the configuration, packaging/dependencies, run commands, and reporting all rolled into one tool.  

![tox Flow](https://tox.readthedocs.io/en/latest/_images/tox_flow.png)

## Travis with Python Flask tox ##
All travis jobs are defined with a .travis file in your root directory of your source control. Below is an example of a Travis CI job that is used to build and test a Python Flask and Angular front-end using [tox](https://tox.readthedocs.io/en/latest/) to setup the environment and run the tests.   

![Python tox Travis Example](https://tijcolem-static-images.s3-us-west-2.amazonaws.com/images/Travis.png)
## Travis Disadvantages ##
Travis can successfully do all of these things and provide many out-of-the-box features. And while it does excel in many areas, Travis does have some limitations worth mentioning.  Travis can test on Linux and Mac only and does not offer support for Windows. If you have a cross-platform type project that requires Windows, Travis will not be able to support these types of jobs.  Also, Travis has limitations on the amount of resources that you can use, which may or may not be sufficient depending on your project's needs. Lastly, Travis has a maximum job time pf 50 minutes, so if you have long-running jobs, Travis may also not support your needs. 


In conclusion, Travis is a powerful and one of the easier CI/CD services that integrates nicely with popular source control services such as GitHub. 

