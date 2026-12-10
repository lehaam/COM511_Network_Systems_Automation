[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 5

## Topics covered

*Containerisation and Docker*

A container packages an application together with its libraries and dependencies, and runs it as an isolated process that shares the host's kernel. Compared with a virtual machine it is much lighter and starts in seconds. Docker is the most common tool for this: a `Dockerfile` describes how to build an image, and `docker run` starts a container from it, with options such as `-p` to map a host port to a container port.

In this lab a custom Apache image (`my-apache`) was built on Ubuntu and run as a container, with host port 8081 mapped to port 80 in the container. The default Apache page confirmed it was serving correctly.

## Personal Notes and research following this session

**How this is used in a real working environment:** Teams use containers so software behaves the same on a developer's laptop, a test server and production. This removes "it works on my machine" problems and makes deployments quick to repeat or roll back.

*Add your own research and links to examples here.*

## Exercises and results

![docker run and docker ps showing the apache-1 container](images/s5-docker-run-apache-container.png)

*Starting the `apache-1` container from the `my-apache` image and confirming it with `docker ps`.*

![Apache2 Ubuntu default page](images/s5-apache-default-page.png)

*The Apache2 default page served from the container.*

## Summary of learning

I learned the difference between an image and a container, how a Dockerfile describes an image, and how port mapping makes a containerised service reachable from the host. Building my own Apache image and seeing the default page served from a container showed me how quickly an environment can be created and removed compared with installing software directly.
