# Docker App Deployment

- [Docker App Deployment](#docker-app-deployment)
  - [Overview](#overview)
  - [Research](#research)
    - [Microservices](#microservices)
      - [What are they?](#what-are-they)
      - [How are they possible?](#how-are-they-possible)
      - [Benefits:](#benefits)
    - [Containers (vs Virtualisation)](#containers-vs-virtualisation)
      - [What’s inside each?](#whats-inside-each)
      - [How Do Containers Work?](#how-do-containers-work)
      - [Benefits \& trade-offs:](#benefits--trade-offs)
    - [Docker](#docker)
      - [What is it?](#what-is-it)
      - [Alternatives:](#alternatives)
      - [How it works (high-level):](#how-it-works-high-level)
      - [Benefits](#benefits-1)
    - [Docker Compose](#docker-compose)
      - [What is it?](#what-is-it-1)
      - [How Does it Work?](#how-does-it-work)
      - [Benefits](#benefits-2)
  - [Run and Pull First Image](#run-and-pull-first-image)
    - [What I Did](#what-i-did)
    - [Why This Step Matters](#why-this-step-matters)
  - [Run Nginx Web Server in Container](#run-nginx-web-server-in-container)
    - [What I Did](#what-i-did-1)
    - [Why This Step Matters](#why-this-step-matters-1)
  - [Remove a Container](#remove-a-container)
    - [What I Did](#what-i-did-2)
    - [Why This Step Matters](#why-this-step-matters-2)
  - [Modify Nginx Default Page](#modify-nginx-default-page)
    - [What I Did](#what-i-did-3)
    - [Why This Step Matters](#why-this-step-matters-3)
  - [Run a Different Container on a Different Port](#run-a-different-container-on-a-different-port)
    - [What I Did](#what-i-did-4)
    - [Why This Step Matters](#why-this-step-matters-4)
  - [Push Modified Nginx Image to Docker Hub](#push-modified-nginx-image-to-docker-hub)
    - [What I Did](#what-i-did-5)
    - [Why This Step Matters](#why-this-step-matters-5)
  - [Automate Image Creation (Dockerfile)](#automate-image-creation-dockerfile)
    - [What I Did](#what-i-did-6)
    - [Why This Step Matters](#why-this-step-matters-6)
  - [Run Sparta App in Container](#run-sparta-app-in-container)
    - [What I Did](#what-i-did-7)
    - [Why This Step Matters](#why-this-step-matters-7)
  - [Use Docker Compose to Run App and Database Containers](#use-docker-compose-to-run-app-and-database-containers)
    - [What I Did](#what-i-did-8)
    - [Why This Step Matters](#why-this-step-matters-8)
  - [Bonus: Different Ways To Automatically Seed the Database](#bonus-different-ways-to-automatically-seed-the-database)
    - [Method 1 – Override the App Command (Seed Then Start)](#method-1--override-the-app-command-seed-then-start)
      - [What I Did](#what-i-did-9)
      - [What I Learnt](#what-i-learnt)
    - [Method 2 – One-off Seed Service](#method-2--one-off-seed-service)
      - [What I Did](#what-i-did-10)
      - [What I Learnt](#what-i-learnt-1)
    - [Why This Step Matters](#why-this-step-matters-9)
  - [Troubleshooting](#troubleshooting)
  - [Websites Used](#websites-used)
  - [Benefits](#benefits-3)
    - [Benefits for Me](#benefits-for-me)
    - [Benefits for the Home Office](#benefits-for-the-home-office)
  - [Key Learning](#key-learning)
    - [Running and Pulling my First Image](#running-and-pulling-my-first-image)
    - [Running an Nginx Web Server in a Docker Container](#running-an-nginx-web-server-in-a-docker-container)
    - [Removing a Container](#removing-a-container)
    - [Modifying Nginx Default Page (in a running container)](#modifying-nginx-default-page-in-a-running-container)
    - [Running a Different Container on a Different Port](#running-a-different-container-on-a-different-port)
    - [Pushing Host-Custom Static Website Container Image to Docker Hub](#pushing-host-custom-static-website-container-image-to-docker-hub)
    - [Automating Docker Image Creation Using a Dockerfile](#automating-docker-image-creation-using-a-dockerfile)
    - [Run the Sparta Test App in a Container](#run-the-sparta-test-app-in-a-container)
    - [Using Docker Compose to Run App and Database Containers](#using-docker-compose-to-run-app-and-database-containers)
  - [Final Reflection](#final-reflection)

## Overview
The aim of this two-day project was to containerise and deploy the Sparta Test App and its MongoDB database using Docker and Docker Compose. I began by exploring key concepts such as virtualisation, containerisation, and microservices before running and customising individual containers locally. I then created and pushed my own Docker images to Docker Hub, automated the build process using a Dockerfile, and finally used Docker Compose to orchestrate a two-tier setup — running both the application and database as connected services. This project demonstrated the full lifecycle of container-based deployment, from image creation and configuration to automation, orchestration, and data persistence.

## Research

### Microservices

#### What are they? 
Microservices are an architectural approach to building software applications as a collection of small, independent services that each perform a specific function. Rather than having one large, tightly connected system (known as a monolith), a microservices architecture breaks an application down into smaller, self-contained components.

Each service runs independently, communicates with others through lightweight APIs, and is designed around a particular business capability. This means that services can be developed, deployed, updated, and scaled separately, without affecting the rest of the system.

The aim of using microservices is to improve efficiency, reliability, and scalability within large or complex applications. Because each service operates independently, teams can work on different parts of the system at the same time, helping to speed up development and make the application more resilient to failure.
 
#### How are they possible? 
Microservices are made possible through advances in technology and modern development practices that allow applications to be split into smaller, self-contained parts. Each service can run its own process, often within lightweight containers such as Docker, which makes it easier to build, deploy, and manage independently.

They rely on clear communication between services, usually through APIs, which act as the “language” that allows each component to send and receive information without needing to know how the others work internally. This separation means that teams can use different programming languages, tools, and frameworks for each service, as long as they follow the same communication standards.

In addition, automation tools for continuous integration and deployment (CI/CD), cloud platforms, and container orchestration systems like Kubernetes all make it possible to coordinate, monitor, and scale these services efficiently. Together, these technologies and practices allow microservices to function smoothly as part of one larger system while maintaining independence and flexibility.

#### Benefits: 
Microservices offer several key benefits that make them ideal for modern, large-scale applications.

Because each service runs independently, updates and deployments can happen without disrupting the entire system. This independent deployability makes it much easier to release new features, fix bugs, or roll back changes quickly and safely.

They also make it possible to scale hotspots — in other words, to increase resources only for the parts of the application that are under the most pressure, rather than having to scale the whole system. This improves efficiency and performance, especially during peak usage.

Another major advantage is tech diversity. Each service can be built using the most suitable technology or programming language for its specific function, rather than being limited to one tech stack across the entire application.

Finally, microservices naturally support resilience patterns. If one service fails, it doesn’t bring down the whole system — other services can continue running normally. This improves reliability and helps maintain a better overall user experience.
### Containers (vs Virtualisation)

#### What’s inside each?
Both virtual machines (VMs) and containers are used to run applications in isolated environments, but they differ in what’s inside and how they operate.

- VM: 
A Virtual Machine (VM) includes the application, its supporting libraries, and an entire guest operating system (OS). Each VM runs on top of a hypervisor, which manages multiple VMs on the same physical machine. Because every VM includes its own OS, they tend to be heavier and slower to start, but offer very strong isolation between environments.

- Container: 
A Container, on the other hand, includes just the application and its required libraries or dependencies. Containers share the host machine’s kernel, rather than running a full guest OS. This makes them much lighter, faster to start, and more efficient in terms of resource usage. Containers achieve isolation through software, not separate operating systems, which allows them to run many applications side by side on the same host without the overhead of multiple OS instances.

#### How Do Containers Work?
Containers work by packaging an application together with everything it needs to run — including its libraries, dependencies, and configuration files — into a single, lightweight unit. This ensures that the application runs consistently across different environments, whether that’s a developer’s laptop, a test server, or the cloud.

Unlike virtual machines, containers share the host operating system’s kernel, which means they don’t need a separate OS for each instance. Instead, they use isolated user spaces created by features like namespaces and cgroups (control groups) in the host OS. These provide process isolation, control over resource usage, and a secure way to run multiple containers on the same system without interference.

Containers are usually managed by container engines such as Docker, which handle the creation, running, and stopping of containers. In larger systems, orchestration tools like Kubernetes are used to manage hundreds or even thousands of containers automatically — keeping them balanced, scalable, and resilient.

#### Benefits & trade-offs:
Containers offer several advantages over traditional virtual machines, particularly when it comes to speed, efficiency, and flexibility.

Because containers share the host operating system’s kernel, they are lightweight and start up much faster than VMs, which each need to boot a full guest OS. This efficiency also means you can run many more containers on the same hardware, making better use of system resources.

Containers also provide consistency across environments — the application runs the same way no matter where it’s deployed. This is especially useful in modern development workflows that use CI/CD pipelines. Combined with orchestration tools like Kubernetes, containers can be easily scaled, updated, and managed as part of a larger system.

However, there are some trade-offs. Because containers share the host OS kernel, they have weaker isolation than VMs, which can make them slightly less secure in some situations. They also depend on the compatibility of the host system — for example, Linux containers won’t run natively on a Windows host without additional software.

In short, containers are ideal when speed, scalability, and efficient resource usage are priorities — while VMs are better suited for full isolation and running different operating systems on the same hardware.

### Docker

#### What is it? 
Docker is a platform that allows developers to build, package, and run applications inside containers. It simplifies the process of creating consistent environments across development, testing, and production by bundling everything the application needs — such as code, libraries, and dependencies — into a single, portable image.

Docker has become one of the most widely used tools for containerisation because it makes it easy to manage, share, and deploy containers at scale. It helps developers avoid the classic “it works on my machine” problem by ensuring that applications behave the same way, no matter where they’re running.

#### Alternatives: 
- Podman 
- containerd
- CRI-O
- LXC

#### How it works (high-level):
Docker works by using a layered approach to package and run applications efficiently.

Images: These are the blueprints for containers. A Docker image contains all the necessary components to run an application, and is built step-by-step using a Dockerfile. Each instruction in the Dockerfile creates a new layer, which helps save time and space since unchanged layers can be reused between builds.

Containers: These are the runtime instances of Docker images. When you run an image, Docker creates a container — an isolated environment where the application runs. Multiple containers can be started from the same image, allowing scalability and consistency.

Docker Engine: This is the core part of Docker that makes everything work. It includes the daemon (which runs in the background and manages containers), the CLI (Command Line Interface) for user commands, and the API that allows other tools to interact programmatically with Docker.

Registries: Docker uses registries, such as Docker Hub, to push and pull images. This makes it easy to share and distribute applications between developers, teams, and environments.

Together, these elements make Docker a powerful and flexible tool for building, running, and managing containers in a consistent and efficient way.

#### Benefits
Docker brings a wide range of benefits that make it a key tool in modern software development and deployment.

One of the biggest advantages is consistency. Docker ensures that applications run exactly the same way across different environments — whether that’s on a developer’s laptop, a test server, or in the cloud. This removes the common “it worked on my machine” problem and makes collaboration between teams much smoother.

Docker also offers speed and efficiency. Containers are lightweight and start up quickly, allowing faster development, testing, and deployment cycles. Because they share the host system’s kernel, multiple containers can run on the same machine without the overhead of separate operating systems.

Another major benefit is scalability. With orchestration tools like Kubernetes or Docker Swarm, teams can easily deploy and manage large numbers of containers, scaling applications up or down depending on demand.

Docker also supports isolation and flexibility. Each container runs independently, so you can update or restart individual services without affecting the rest of the system. Plus, developers have tech stack flexibility — they can choose the best tools, frameworks, or languages for each part of an application.

Finally, Docker has a strong ecosystem and community, with access to thousands of pre-built images on Docker Hub. This makes it faster to get started and easier to integrate with existing CI/CD pipelines and DevOps workflows.

### Docker Compose

#### What is it?
Docker Compose is a tool used to define and manage multi-container Docker applications. Instead of running each container manually with long command-line instructions, Docker Compose allows you to describe the entire setup — including all services, networks, and volumes — in a single docker-compose.yml file.

It’s especially useful for applications that rely on multiple components, such as a web app with a database and a backend API. With just one command, Docker Compose can bring up all these containers together, ensuring they communicate correctly and run as one integrated system.

#### How Does it Work?
Docker Compose works by using a YAML configuration file (docker-compose.yml) to define all the services your application needs.

Each service in the file represents a container and includes details such as which image to use, environment variables, ports, volumes, and network connections.

When you run the command docker-compose up, Docker Compose:
1. Reads the configuration file.
2. Builds any images needed (if a Dockerfile is specified).
3. Creates and starts all the defined containers, linking them together on a shared network.

It manages the full lifecycle of the application — you can start, stop, scale, and rebuild services easily with simple commands. For example, docker-compose down stops and removes all containers, networks, and volumes defined in the file, keeping everything clean and consistent.

#### Benefits
Docker Compose offers several key benefits, especially for development and testing environments.
- **Simplified setup**: Everything is defined in one file, so it’s easy to bring up an entire multi-container environment with a single command.
- **Consistency**: Ensures everyone on the team runs the application in the same environment, avoiding setup differences between machines.
- **Automation**: Builds, starts, and links containers automatically, reducing repetitive manual steps.
- **Scalability**: You can scale individual services up or down with one command (e.g., docker-compose up --scale app=3).
- **Reusability**: The same configuration can be used across environments — local development, staging, or production — with minimal changes.

Overall, Docker Compose makes it simple to manage complex applications, speeds up development, and ensures reliable, consistent environments.

## Run and Pull First Image
For this step, I verified my Docker installation by running the hello-world image.
This image is designed to test that Docker is working correctly by running a very small container that prints a confirmation message and then exits.

### What I Did
1. Opened Git Bash and ran the command:

`docker run hello-world`

On the first run, Docker could not find the image locally, so it automatically pulled it from Docker Hub.
This was shown in the terminal output:

`Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world`

Once downloaded, the container executed and displayed the message:

```
Hello from Docker! 
This message shows that your installation appears to be working correctly.
```

![alt text](<images/first hello-world.png>)

2. I then ran:

`docker ps -a`

to check the list of containers, and could see the hello-world containers listed with a status of Exited (0), meaning they completed successfully.

![alt text](<images/docker ps -a.png>)

1. Running:

`docker images`

showed that the hello-world image had been downloaded and was now stored locally.

![alt text](images/docker-images.png)

4. When I ran the same command again:

`docker run hello-world`

it executed instantly — no download step this time — because the image was already cached on my machine.

![alt text](<images/second hello-world.png>)

5. I also confirmed visually in Docker Desktop that the hello-world containers appeared there, both with an “Exited” status.
6. 
![alt text](images/docker-desktop-hello-world.png)

### Why This Step Matters
This simple task confirmed that:

- Docker is correctly installed and running.
- My local environment is connected to Docker Hub.
- I understand the basic workflow: pull image → create container → run → exit → verify.

## Run Nginx Web Server in Container
The purpose of this task was to download and run the Nginx web server inside a Docker container, exposing it on port 80 so I could access the default web page locally through my browser.

### What I Did
1. Pulled the Nginx image from Docker Hub to my local machine:

`docker pull nginx:latest`

![alt text](<images/docker-pull-nginx latest.png>)

This downloaded the official Nginx image layers, as shown in the terminal output.
Each “Pull complete” line confirmed that a layer of the image had been successfully downloaded and stored locally.

2. Ran the Nginx container, giving it a custom name and mapping the container’s port 80 to port 80 on my local machine:

`docker run -d --name nginx1 -p 80:80 nginx:latest`

![alt text](images/docker-run-nginx.png)

- -d runs the container in detached mode (in the background).
- --name nginx1 assigns a readable name to the container.
- -p 80:80 maps the container’s port 80 to my local port 80 so I can access it from my browser.

3. Checked that the container was running:

`docker ps`

![alt text](images/docker-ps.png)

The container appeared in the list with the name nginx1, image nginx:latest, and a status of “Up”, confirming it was running successfully.

4. Tested the web server by visiting http://localhost in my browser.
   
![alt text](images/welcome-to-nginx.png)

The default Nginx welcome page appeared, showing that the container was serving web content correctly through port mapping.

5. Stopped the container once I’d verified it was working:

`docker stop nginx1`

![alt text](images/docker-stop-nginx1.png)

The container stopped cleanly, ready for the next task.

### Why This Step Matters
- This was my first example of running a real, production-grade service inside Docker.
- It demonstrated how containers can host isolated applications quickly, reproducibly, and without affecting the host system setup.
- This same process is used in production to deploy lightweight web servers or APIs in seconds.

## Remove a Container
The purpose of this step was to learn how to remove a container, understand the error that occurs when trying to delete a running one, and practise verifying that containers have been successfully stopped and removed.

### What I Did
1. I began by starting my Nginx container again using:

`docker start nginx1`

![alt text](images/docker-start-nginx1.png)

This confirmed that the container could be restarted after being stopped in the previous task.

2. I then tried to remove the running container with:

`docker rm nginx1`

As expected, Docker returned an error message:

`“Error response from daemon: cannot remove container 'nginx1': container is running: stop the container before removing or force remove”`

![alt text](images/docker-rm-nginx-running.png)

This confirmed that containers must be stopped before they can be removed (unless the -f flag is used).

3. To fix the issue, I first stopped the container:

`docker stop nginx1`

4. Then, once stopped, I removed it successfully:

`docker rm nginx1`

Docker confirmed removal by printing the container name back to the terminal (nginx1).

5. I verified that the container was no longer present by running:

`docker ps -a`

![alt text](images/docker-ps-a-all-containers-gone.png)

The output showed no containers remaining.

6. I also double-checked visually in Docker Desktop, which showed an empty container list with the message “Your running containers show up here.”
   
![alt text](images/docker-desktop-no-containers.png)

### Why This Step Matters
- Understanding how to manage and remove containers is a core Docker skill.
- It reinforces how containers are isolated and ephemeral — they can be started, stopped, and removed without affecting other parts of the system. 
- This also prepares for automated build and cleanup steps later when using Dockerfiles and Docker Compose.

## Modify Nginx Default Page
The aim of this task was to access the shell of my running Nginx container and customise its default webpage (index.html) to display my own message instead of “Welcome to nginx!”.

### What I Did
1. Started a new Nginx container called nginx-edit, exposing it on port 80:

`docker run -d --name nginx-edit -p 80:80 nginx:latest`

2. Accessed the container’s shell to make changes directly inside it:

`docker exec -it nginx-edit sh`

![alt text](images/docker-exec-it-nginx-edit-sh.png)

The # prompt confirmed that I was now inside the container.

3. Navigated to the default Nginx web directory:

`cd /usr/share/nginx/html`

I used ls to check the contents and confirm that index.html was there.

4. Created a quick backup of the existing file before making changes:

`cp index.html index.html.bak`

5. Edited the file using nano (I accidentally typed nani the first time, but quickly corrected it!):

`nano index.html`

![alt text](images/docker-exec-nani-not-nano.png)

6. Inside the editor, I changed both the `<title>` and the `<h1>` header to read:

`Welcome to the Tech511 Dreamteam!`

![alt text](images/changes-to-index-html.png)

7. Saved and exited nano (Ctrl S, Ctrl X), then returned to my local machine and opened a browser at:

http://localhost

- At first, it still showed the original “Welcome to nginx!” message — which had me puzzled for a moment!
- After a quick refresh, the new custom page appeared. 🎉
- My modified “Welcome to the Tech511 Dreamteam!” message displayed exactly as intended.
  
![alt text](images/changed-nginx-page-local-host.png)

### Why This Step Matters
- This step showed how powerful containers are for live experimentation — I could:
  - Enter a running container,
  - Edit a live file directly,
  - Instantly see the change reflected in my browser.
- In production, this kind of change would usually be automated with a Dockerfile, but it was helpful to understand what’s happening behind the scenes before moving on to container image creation.

## Run a Different Container on a Different Port
The goal of this step was to understand what happens when two containers try to use the same port on the host machine, and how to resolve port conflicts by exposing containers on different ports.

### What I Did
1. I already had my nginx-edit container running on port 80, so I tried to run a new container using the provided image:

`docker run -d --name dreamteam80 -p 80:80 daraymonsta/nginx-257:dreamteam`

As expected, this produced an error message explaining that port 80 was already allocated — Docker does not allow two containers to bind to the same host port simultaneously.

![alt text](images/docker-run-fail-port-allocated.png)

2. To clean things up, I removed the failed container attempt:

`docker rm -f dreamteam80`

3. I then re-ran the same image, but this time exposed it on a different host port (port 90 instead of 80):

`docker run -d --name dreamteam90 -p 90:80 daraymonsta/nginx-257:dreamteam`

![alt text](images/docker-run-worked-new-port.png)

4. Once it started successfully, I checked that it was running:

`docker ps`

The container appeared in the list, showing 0.0.0.0:90->80/tcp, confirming that the mapping was correct.

5. Finally, I opened http://localhost:90 in my browser, and the new container’s webpage loaded instantly — showing that it was running smoothly on its new port.

### Why This Step Matters
- This task reinforced how port mapping works in Docker and why it’s such a crucial concept for multi-container environments.
- It also demonstrated a realistic scenario: when deploying multiple web services, each container can serve on a different host port, ensuring no conflicts while maintaining isolation and flexibility.

## Push Modified Nginx Image to Docker Hub
The aim of this task was to take the modified Nginx container I created earlier (with my custom “Welcome to the Tech511 Dreamteam!” homepage), turn it into a reusable Docker image, and then push it to Docker Hub so it could be accessed and run from anywhere.

### What I Did
1. I began by logging into Docker Hub directly from the terminal to authenticate my local Docker client:

`docker login`

2. Once logged in, I created a new image from my running Nginx container (nginx-edit) using the docker commit command:

`docker commit nginx-edit laurenksmith/nginx-tech511`

This created a snapshot of the container’s current state, including the modified HTML file I had edited earlier.

![alt text](images/docker-login-commit-grep.png)

3. I then confirmed that the image had been created successfully by listing my local images:

`docker images`

The new image appeared with the repository name laurenksmith/nginx-tech511.

4. Next, I pushed the image to Docker Hub:

`docker push laurenksmith/nginx-tech511:v1`

![alt text](images/docker-push.png)

The terminal showed each layer being uploaded, followed by a confirmation message once the push completed.

5. I verified the upload by visiting my Docker Hub account in the browser, where my new repository and image were visible.

6. To test it worked correctly, I ran the image directly from Docker Hub (rather than my local cache):

`docker run -d -p 8080:80 laurenksmith/nginx-tech511:v1`

![alt text](images/building-container.png)

7. When I opened http://localhost:8080, I saw my custom “Welcome to the Tech511 Dreamteam!” page again — this time served from an image pulled fresh from Docker Hub.
   
![alt text](images/changed-nginx-page-8080.png)

### Why This Step Matters
- This step completed the workflow from container creation to public distribution.
- It demonstrated how Docker enables consistent and shareable environments, reducing “it works on my machine” issues and improving collaboration between developers.
- Having my own image stored on Docker Hub means I can now use it in future builds, Docker Compose setups, or even cloud deployments without redoing any configuration.

## Automate Image Creation (Dockerfile)
The goal of this step was to automate the process of building my custom Nginx image (with my personalised “Tech511 Dreamteam” homepage) instead of manually editing containers and committing changes.
By using a Dockerfile, I created a repeatable and version-controlled process that can build the same image consistently every time.

### What I Did
1. I began by creating a new project folder named tech511-mod-nginx-dockerfile and navigated into it:
   
```bash
mkdir tech511-mod-nginx-dockerfile
cd tech511-mod-nginx-dockerfile
```

2. Inside this folder, I created a simple index.html file containing my custom homepage message, using a heredoc command:

```html
cat > index.html << 'EOF'
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Dreamteam</title>
  </head>
  <body>
    <h1>Welcome to the Tech511 Dreamteam! (Dockerfile build)</h1>
  </body>
</html>
EOF
```
![alt text](images/changing-nginx-index-html-file.png)

This file would replace the default Nginx homepage inside the container.

3. Next, I created a Dockerfile to define the image build process:

```bash
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
```

This tells Docker to start with the standard Nginx image, then overwrite its default homepage with my own file.

4. To build the image, I ran:

`docker build -t laurenksmith/tech511-nginx-automation:v1 .`

![alt text](images/troubleshooting-no-period-end-of-docker-build.png)

(The . at the end specifies the build context — the current directory containing both the Dockerfile and the HTML file. I realised this when I tried this command without the . and it didn't work!)

![alt text](images/nginx-automation-v1-built.png)

5. Once the build completed successfully, I verified it by checking my local images:

`docker images`

6. I then tested it by running a new container using this automated image:

`docker run -d --name nginx-auto -p 8081:80 laurenksmith/tech511-nginx-automation:v1`

![alt text](images/running-nginx-auto-port-8081.png)

7. Visiting http://localhost:8081
 displayed my customised “Welcome to the Tech511 Dreamteam! (Dockerfile build)” page, confirming that the image worked exactly as intended.

![alt text](images/replaced-nginx-page.png)

8. Finally, I pushed the automated image to Docker Hub:

`docker push laurenksmith/tech511-nginx-automation:v1`

![alt text](images/push-nginx-auto-v1.png)

9. I confirmed the upload by viewing my repository in Docker Hub, where the image and tag were listed.

### Why This Step Matters
- This task demonstrated the power of Infrastructure as Code (IaC) — by defining my image setup in a simple text file, I can now recreate or share the exact same environment anytime.
- It represents a professional, scalable approach to Docker usage, and forms the foundation for future automation tools like Docker Compose and CI/CD pipelines.

## Run Sparta App in Container
The goal of this step was to take the existing Sparta Test App (a Node.js web application) and containerise it using a Dockerfile. This allowed me to run the app inside a container — completely isolated from my local environment — and make the setup reproducible and portable.

### What I Did
1. I began by navigating into my new project directory:

`cd tech511-sparta-app-docker/`

2. Inside this directory, I created a Dockerfile that defines how to build the image for the Sparta Test App:

```bash
FROM node:20
LABEL maintainer="Lauren <laurenkimsmith@gmail.com>"
WORKDIR /usr/src/app
COPY app /usr/src/app
COPY package*.json ./
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
```
![alt text](images/cat-dockerfile.png)

- FROM node:20 specifies the base image (Node.js v20).
- WORKDIR sets the working directory inside the container.
- COPY copies both the app files and package.json into the container.
- RUN npm install installs dependencies.
- EXPOSE 3000 defines the port the app runs on.
- CMD ["npm", "start"] tells Docker how to start the app when the container runs.

1. I built the image:

`docker build -t laurenksmith/sparta-node-app .`

![alt text](images/finished-building-app-docker.png)

4. Once the build completed successfully, I verified that the image existed:

`docker images | grep sparta-node-app`

![alt text](images/docker-images-showing-app.png)

5. I then ran a container from this image, mapping port 3000 on my local machine to port 3000 inside the container:

`docker run -d --name sparta-app -p 3000:3000 laurenksmith/sparta-node-app:v1`

![alt text](images/running-sparta-app.png)

The -d flag runs it in detached mode so it stays running in the background.

6. To confirm the container was active, I ran:

`docker ps`

The output showed my running container and confirmed that port 3000 was correctly mapped.

7. I then visited http://localhost:3000 in my browser and saw the message:
<br>“Welcome to the Sparta Test App — The app is running correctly.” <br>
This confirmed that the containerised app was fully functional.

![alt text](images/sparta-app-running.png)

8. Finally, I pushed my custom image to Docker Hub:
   
```bash
docker login
docker push laurenksmith/sparta-node-app:v1
```
![alt text](images/pushing-app-to-docker-hub-finished.png)

9. I verified that it appeared in my Docker Hub repository.

### Why This Step Matters
- This step demonstrated the core benefit of Docker: the ability to package an entire application — code, dependencies, and runtime — into a single, consistent image that runs identically anywhere.
- By running the Sparta Test App in a container, I confirmed that the environment is completely self-contained and reproducible, laying the foundation for future CI/CD automation and multi-container applications using Docker Compose.

## Use Docker Compose to Run App and Database Containers
The goal of this final step was to use Docker Compose to run both the Sparta Node.js app and the MongoDB database together as separate containers that communicate with each other. This demonstrates how multi-container applications can be defined, managed, and deployed easily using one configuration file.

### What I Did
1. I stayed within the same project directory as the previous step:

`~/github/tech511-sparta-app-docker`

This folder already contained my app and Dockerfile, so it made sense to use it as the base for this final setup.

2. I created a new file named `docker-compose.yaml` in this directory:

```yaml
cat > docker-compose.yaml << 'EOF'
version: "3.8"

services:
  mongo:
    image: mongo:7.0
    container_name: mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

  web:
    image: laurenksmith/sparta-node-app:v1
    container_name: sparta-app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=mongodb://mongo:27017/posts
    depends_on:
      - mongo

volumes:
  mongo-data:
EOF
```
![alt text](images/creating-docker-compose-yaml.png)

What this does:
- The `mongo` service runs a MongoDB container with a named volume (`mongo-data`) to persist data.
- The `web` service runs my prebuilt app image from Docker Hub.
- The environment variable `DB_HOST` links the two containers by referencing mongo — Docker Compose automatically creates an internal network where service names act as hostnames.
- `depends_on` ensures that the database starts before the app container.

3. I brought both containers up using Docker Compose:

`docker compose up -d`

![alt text](images/bring-both-containers-up.png)
<br>
![alt text](images/docker-compose-up-working.png)

4. Running `docker compose ps` confirmed that both services were up and healthy, with the app container mapped to port 3000 and the Mongo container mapped to port 27017.
   
![alt text](images/docker-compose-ps-shows-both-containers-up-and-working.png)

5. I opened my browser and navigated to:

http://localhost:3000

![alt text](images/app-running-from-docker-hub.png)

The Sparta Test App loaded successfully. However, when I visited /posts, the page was initially empty — as expected, because the database hadn’t been seeded yet.

![alt text](images/posts-page-there-not-yet-seeded.png)

6. To manually seed the database, I accessed the app container’s shell:

`docker exec -it sparta-app sh`

7. Inside the container, I ran the seed script:

`node seeds/seed.js`

![alt text](images/seeding-database.png)

8. Once it completed, I exited the container using:

`exit`

9. I refreshed the /posts page in the browser, and the seeded posts appeared — confirming that the app and MongoDB containers were communicating correctly and the database had been successfully populated.
    
![alt text](images/database-now-seeded.png)

10. To finish, I stopped and removed the running containers:

`docker compose down`

![alt text](images/remove-and-recreate-containers-new-automated-seeding.png)

(I used docker compose down -v later when I wanted to remove the volume and start fresh.)

### Why This Step Matters
This step demonstrated how a real-world application (frontend and database) can be run together using container orchestration, all from a single configuration file.
It brings together everything learnt throughout the project — building images, running containers, linking services, and managing data persistence — and it’s a perfect foundation for more advanced topics like automated seeding, container health checks, and cloud deployment.

## Bonus: Different Ways To Automatically Seed the Database
The aim of this step was to explore different ways to automatically seed the database instead of manually connecting to the container each time.
I implemented and tested two different approaches — one that seeds the database automatically each time the app starts, and another that runs seeding as a one-off service when needed.

### Method 1 – Override the App Command (Seed Then Start)
In this method, I updated the web service section of my docker-compose.yaml file to run the seeding script first, and then start the app.
This ensures that every time the container starts, the seed data is inserted before the application runs.

```yaml
version: "3.8"

services:
  mongo:
    image: mongo:7.0
    container_name: mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--host", "localhost", "--eval", "db.adminCommand('ping')"]
      interval: 5s
      timeout: 3s
      retries: 10

  web:
    image: laurenksmith/sparta-node-app:v1
    container_name: sparta-app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=mongodb://mongo:27017/posts
    depends_on:
      mongo:
        condition: service_healthy
    command: sh -c "node seeds/seed.js && npm start"

volumes:
  mongo-data:
```
![alt text](images/corrected-indentation-in-vs-code.png)

#### What I Did
1. I added a health check to the MongoDB service to make sure the database was ready before the seeding command ran.
2. I modified the app’s startup command so that it executed node seeds/seed.js before npm start.
3. When I ran:

`docker compose up -d`

the app container automatically seeded the database and then launched normally.

4. I refreshed /posts and saw that the seed data appeared straight away without me manually running the script.

![alt text](images/reseeded-posts-page-overriding-app-command.png)

#### What I Learnt
- Overriding the command property allows me to chain multiple startup actions in a single container.
- The MongoDB health check ensures the database is actually ready before the seeding script runs.
- This is the most seamless method, as it happens automatically whenever the containers are started.

### Method 2 – One-off Seed Service
This method separates seeding into its own temporary container that runs once and then exits.
It’s useful when I only want to seed manually (for example, after clearing volumes or resetting the database).

```yaml
services:
  mongo:
    image: mongo:7.0
    container_name: mongo
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--host", "localhost", "--eval", "db.adminCommand('ping')"]
      interval: 5s
      timeout: 3s
      retries: 10

  web:
    image: laurenksmith/sparta-node-app:v1
    container_name: sparta-app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=mongodb://mongo:27017/posts
    depends_on:
      mongo:
        condition: service_healthy

  seed:
    image: laurenksmith/sparta-node-app:v1
    depends_on:
      mongo:
        condition: service_healthy
    environment:
      - DB_HOST=mongodb://mongo:27017/posts
    command: node seeds/seed.js
    restart: "no"

volumes:
  mongo-data:
```
![alt text](images/seeding-one-off-seed-service.png)

#### What I Did
1. I defined a new service called seed, which runs the same image as my app but executes only the seeding command.
2. I ran:
```
docker compose up -d        # start app and database normally
docker compose run --rm seed
```

The seed service ran once, seeded the database, and exited automatically.

3. I verified that the data appeared on the /posts page, and confirmed that the seed container did not remain running afterwards.

![alt text](images/reseeded-posts-page-one-off-seed-service.png)

#### What I Learnt
- Using a dedicated seeding service provides more control — I can seed on demand without modifying the main app’s behaviour.
- The --rm flag cleans up the container once it finishes running.
- The same image can serve multiple roles (app and seeding) depending on the command executed.

### Why This Step Matters
- Automating database seeding is an important step toward fully automated deployments.
- It ensures that new environments (e.g., test or staging) start with the required baseline data every time.
- Learning both methods helped me understand the trade-offs:
- The app command override is quick and seamless but runs every startup.
- The one-off seed service is cleaner for production-like setups where seeding only happens occasionally.
- Together, they complete my understanding of how to manage multi-container applications and prepare data environments automatically using Docker Compose.

## Troubleshooting
Throughout the project, I encountered a few issues while working with Docker and Docker Compose — each one helped me understand the platform more deeply.

| Issue                                                                            | Cause                                                                   | Solution                                                                                                         |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **“docker: ‘docker buildx build’ requires 1 argument”**                          | I forgot to specify the build context (`.`) when building my image.     | Re-ran the build command with `.` at the end: `docker build -t laurenksmith/tech511-nginx-automation:v1 .`       |
| **Browser still showing the old Nginx homepage after editing index.html**        | The page was being cached by my browser.                                | Performed a **hard refresh (Ctrl + F5)** to load the updated content.                                            |
| **Error when trying to remove a running container**                              | Docker doesn’t allow containers to be removed while still running.      | Stopped the container first using `docker stop <container-name>` and then re-ran `docker rm <container-name>`.   |
| **Port conflict when starting a second container on port 80**                    | The host machine can only bind one container per port.                  | Re-ran the container using a different host port, e.g. `-p 90:80`.                                               |
| **Seeding didn’t work on first attempt**                                         | MongoDB service hadn’t fully initialised when the app tried to connect. | Added a **health check** and used the `depends_on` condition to ensure MongoDB was ready before the app started. |
| **Confusion over being “stuck” in the container shell (prompt starting with #)** | I was still inside the container environment.                           | Typed `exit` to return to my main Bash terminal.                                                                 |

Each of these challenges reinforced my understanding of how Docker manages processes, networks, and system resources — especially how interdependent containers communicate within the same Compose network.

## Websites Used
- [Udemy - What are microservices?](https://blog.udemy.com/what-are-microservices/?utm_source=adwords&utm_medium=udemyads&utm_campaign=Search_Keyword_Beta_Prof_la.DE_cc.ROW-German&campaigntype=Search&portfolio=ROW-German&language=DE&product=Course&test=&audience=Keyword&topic=Microservices&priority=Beta&utm_content=deal4584&utm_term=_._ag_164224356199_._ad_706341886055_._kw_microservices%20kurs_._de_c_._dm__._pl__._ti_aud-2268488108639:kwd-402588063020_._li_9195594_._pd__._&matchtype=b&gad_source=1&gad_campaignid=21485730605&gbraid=0AAAAADROdO3cdpem4PXm84eY8Mb9beTnt&gclid=Cj0KCQjwsPzHBhDCARIsALlWNG1m014vrhALEBVbJD3BjfqDiFM3QNDJwYKwaD7bbX7Q-DJfYXDGJ-gaAqQXEALw_wcB)
- [AWS - Microservices](https://aws.amazon.com/microservices/)
- [Geeks for Geeks - Microservices](https://www.geeksforgeeks.org/system-design/microservices/)
- [AWS - Getting started with containers](https://aws.amazon.com/containers/getting-started/)
- [AWS - Containers vs Virtual Machines](https://aws.amazon.com/compare/the-difference-between-containers-and-virtual-machines/)
- [Atlassian - Containers vs Virtual Machines](https://www.atlassian.com/microservices/cloud-computing/containers-vs-vms)
- [Docker docs - Docker Overview](https://docs.docker.com/get-started/docker-overview/)
- [Geeks for Geeks - What is Docker?](https://www.geeksforgeeks.org/devops/introduction-to-docker/)
- [Docker docs - Docker Compose](https://docs.docker.com/compose/)
- [Docker docs - Multi-container applications](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/)
- [Geeks for Geeks - Docker Compose](https://www.geeksforgeeks.org/devops/docker-compose/)

## Benefits

### Benefits for Me
- I gained a strong understanding of the full containerisation lifecycle — from creating images and modifying containers, to publishing on Docker Hub and orchestrating multi-container systems.
- I learned how to troubleshoot Docker-specific issues using commands like docker ps, docker logs, and docker exec.
- I developed confidence working with Dockerfiles and Docker Compose, understanding how these fit into wider DevOps workflows (such as CI/CD pipelines).
- This project helped me connect theory (microservices, containerisation, orchestration) to practical implementation.
- I built a repeatable workflow that can now be applied to larger, multi-tier applications or cloud deployments.

### Benefits for the Home Office
- Containerisation enables consistent, portable environments — crucial for large-scale, multi-team organisations.
- By using Docker and Docker Compose, services can be deployed faster and more reliably across environments, reducing “it works on my machine” issues.
- The use of containers supports microservices architecture, making systems easier to scale, maintain, and test independently.
- Container-based setups can be integrated with CI/CD pipelines, improving release speed and reliability while maintaining strict version control.
- The techniques learned here can contribute directly to the Home Office’s focus on efficient, secure, and scalable infrastructure within mission-critical systems.

## Key Learning

### Running and Pulling my First Image
- Running a Docker image for the first time automatically pulls it from Docker Hub if it isn’t already available locally.
- Once downloaded, it can be re-used instantly, showing how Docker efficiently caches images.
- The “Hello from Docker!” message confirms that Docker Desktop, the daemon, and the CLI are all communicating correctly.
- Even though the container exits immediately, it still appears under `docker ps -a`, demonstrating that Docker containers can be inspected after they’ve run.
  
### Running an Nginx Web Server in a Docker Container
- Docker makes it easy to run a web server in seconds without installing Nginx on the host machine.
- Using `-p host:container` lets me control which ports are exposed externally.
- The `docker ps` command shows running containers, while `docker stop` gracefully shuts them down.
- The default Nginx image provides an instant web server environment, which can later be customised or extended using a Dockerfile.
  
### Removing a Container
- You cannot remove a running container — it must first be stopped or force removed.
- Docker provides clear error messages that guide the correct next step.
- It’s good practice to regularly remove unused or exited containers to keep your environment tidy.
- The `docker ps -a` command and Docker Desktop both provide quick visual confirmation of what’s running (or not).
- Each running container has its own isolated filesystem, meaning I could modify files inside it independently of my local machine.
  
### Modifying Nginx Default Page (in a running container)
- Each running container has its own isolated filesystem, meaning I could modify files inside it independently of my local machine.
- The default Nginx web files live in `/usr/share/nginx/html`.
- Even small typos (like `nani` instead of `nano`!) are caught easily with Docker’s feedback in the terminal.
- Browser caching can cause temporary confusion — sometimes a page refresh or hard refresh is needed to see changes made inside a running container.
- Once edited, the change took effect immediately without restarting the container.

### Running a Different Container on a Different Port
- Only one container at a time can use a specific host port.
- The `-p host:container` flag allows full control over which ports are exposed externally.
- Docker makes it easy to run multiple containers from the same image simultaneously, as long as each uses a unique host port.
- Removing unused or conflicting containers keeps the environment tidy and prevents runtime errors.

### Pushing Host-Custom Static Website Container Image to Docker Hub
- The `d`ocker commit` command captures the current state of a running container, turning it into a reusable image.
- Once pushed to Docker Hub, the image becomes portable — it can be pulled and run on any system with Docker installed.
- Docker Hub acts as a central registry, making it easy to share or deploy images remotely.
- Although `docker commit` is useful for quick snapshots, in real projects we use a Dockerfile to automate and version image creation (which is what the next task will focus on).

### Automating Docker Image Creation Using a Dockerfile
- Dockerfiles make image creation repeatable and automated, removing the need for manual edits or container commits.
- Every command in a Dockerfile creates a new layer, which Docker caches for faster rebuilds.
- The `COPY` command is an efficient way to include local files in the image.
- Using tags like `v1`, `v2`, etc., helps track and version different image iterations.
- Understanding the build context (`.`) is key — forgetting it results in the “requires 1 argument” error I initially encountered!

### Run the Sparta Test App in a Container
- How to containerise a Node.js app using a Dockerfile.
- The structure of a multi-step build: from base image → install dependencies → expose ports → define startup command.
- How to run containers in detached mode with port mapping for local testing.
- The importance of Docker Hub for sharing and deploying images remotely.
- Each Dockerfile instruction creates a layer, so efficient layering can make builds faster and cleaner.

### Using Docker Compose to Run App and Database Containers
- Docker Compose provides a simple, declarative way to manage multi-container applications with just one command.
- Service names act as hostnames on Docker’s internal network — allowing containers to communicate without using IP addresses.
- The depends_on instruction ensures proper container startup order.
- Using a volume for MongoDB data persistence prevents data loss between container restarts.
- I learnt how to manually seed a database from inside a running container using docker exec.
- The workflow confirmed that my Docker image works seamlessly within a two-tier setup.

## Final Reflection
This two-day project brought together everything I’ve learned throughout the DevOps module. It reinforced the importance of automation, consistency, and scalability in modern software delivery. By the end of the project, I had:

- Built and customised multiple Docker images.
- Created, tagged, and pushed those images to Docker Hub.
- Orchestrated multiple containers using Docker Compose.
- Experimented with different database seeding strategies — both manual and automated.
- Understood how containers interact via networking and environment variables.

I also gained valuable insight into problem-solving under time constraints — breaking down issues logically and referring to container logs or configuration files to identify root causes. This project felt like a clear step up in technical confidence. I now feel much more prepared to:

- Work within a DevOps environment.
- Support or extend containerised deployments.
- Contribute to scalable infrastructure solutions that use Docker or Kubernetes.

Ultimately, this project helped me see how containerisation underpins almost all modern cloud-based and microservice-oriented systems — and it was a great opportunity to put everything I’ve learned so far into practice.