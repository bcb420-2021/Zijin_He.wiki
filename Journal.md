__TOC__

# 0 Course Set up
## 0.1 Docker
**Objective**
* Understand the purpose of using docker.
* Set up docker for BCB420 using the image provided.

**Estimate duration**
4h

**Progress**
* Study the material from Lecture 1 Docker
* Browse the tutorial for [Docker](https://docker-curriculum.com/)
* Install Docker and set up image.

**Record**
* A docker is a container, like a vitual machine, you can keep its environment consistent for your pipeline, or change the environment for testing in different containers.

* Container are created by image. This is like a picture of the container and it records everything that need for building this container.

* Install Docker and set up image following the instruction in https://bcb420-2021.github.io/R_basics/r-install.html#r_docker

* Meet the error that wsl 1 cannot find docker command. Follow the instruction in [Docker Desktop WSL 2 backend](https://docs.docker.com/docker-for-windows/wsl/) to change the wsl verion to 2.

```
PS C:\WINDOWS\system32>  wsl.exe -l -v
  NAME                   STATE           VERSION
* Ubuntu                 Running         1
  docker-desktop-data    Running         2
  docker-desktop         Running         2
PS C:\WINDOWS\system32> wsl --set-version Ubuntu 2
```

* Meet the error that docker cannot recognize option "-v", I manually type the overall commands and it install successfully.
```
PS C:\Users\Eplan\Documents\BCB420> docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021
Unable to find image 'risserlin/bcb420-base-image:winter2021' locally
winter2021: Pulling from risserlin/bcb420-base-image
171857c49d0f: Pull complete                                                                                             419640447d26: Pull complete                                                                                             61e52f862619: Pull complete                                                                                             268e96863ea0: Pull complete                                                                                             438183538f3b: Pull complete                                                                                             0365341983d4: Pull complete                                                                                             359d5672bfa8: Pull complete                                                                                             f3814ae36732: Pull complete                                                                                             29aaac65a768: Pull complete                                                                                             6cda144ee99b: Pull complete                                                                                             217df37dc4e6: Pull complete                                                                                             851ee7e7deea: Pull complete                                                                                             6ea7d969e239: Pull complete                                                                                             d067951284a1: Pull complete                                                                                             b7001b3c7d55: Pull complete                                                                                             de3a0801a70b: Pull complete                                                                                             66ebd9f26284: Pull complete                                                                                             6580293b7b22: Pull complete                                                                                             5ae5e386bc22: Pull complete                                                                                             3348ff7079f1: Pull complete                                                                                             2c6bcd2f64d6: Pull complete                                                                                             bdd1c2c150bf: Pull complete                                                                                             Digest: sha256:fb503ac62f8596c37be8a1617d9f1d9223ef7202053dbda28c5ce9f177c5c310
Status: Downloaded newer image for risserlin/bcb420-base-image:winter2021
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] userconf: executing...
[cont-init.d] userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```

* Docker also shows the container built from BCB420 base image:

![Docker ](https://github.com/bcb420-2021/Zijin_He/blob/main/Journal/Images/docker%20ini.png)

**Reference**
* Docker for beginners https://docker-curriculum.com/

* Slides from BCB420-Computational Systems Biology Docker by Ruth Isserlin 

* Docker Desktop WSL 2 backend https://docs.docker.com/docker-for-windows/wsl/

## 0.2