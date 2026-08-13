#  Containerized WordPress Application on AWS EC2

##  Project Overview

This project demonstrates the deployment of a **WordPress application using Docker containers on an AWS EC2 instance**.

The application consists of two Docker containers:

-  **MySQL Container** – Provides the database for WordPress.
-  **WordPress Container** – Runs the WordPress application.

Both container images are obtained from **Docker Hub** and used to create containers with the `docker run` command.


## Technologies Used

| Technology   | Purpose                              |
| ------------ | ------------------------------------ |
| AWS EC2      | Hosts the Docker environment         |
| Docker       | Containerization platform            |
| Docker Hub   | Source of MySQL and WordPress images |
| MySQL        | WordPress database                   |
| WordPress    | Web application                      |
| Amazon Linux | EC2 operating system                 |
| SSH          | Remote connection to EC2             |


## Architecture Overview
![alt text](image/architecture.png)


### Project Flow

```text
AWS EC2
   │
   ▼
Install Docker
   │
   ▼
Pull Images from Docker Hub
   │
   ├───────────────┐
   ▼               ▼
MySQL Image    WordPress Image
   │               │
   ▼               ▼
MySQL Container  WordPress Container
   │               │
   └───────┬───────┘
           │
      Container Link
           │
           ▼
     WordPress App
           │
           ▼
EC2 Public IP : Mapped Port
```




##  Project Implementation

### 1. Create an AWS EC2 Instance

Create an EC2 instance using **Amazon Linux**.

Configure the Security Group to allow:

* SSH – Port `22`
* Required WordPress/application port

![alt text](image/w4.png)

---

### 2. Connect to EC2 Using SSH

Connect to the EC2 instance:

```bash
ssh -i your-key.pem ec2-user@<EC2-Public-IP>
```
![alt text](image/w7.png)
---

### 3. Install Docker
```bash
sudo yum update -y
sudo yum install docker -y
sudo systemctl start docker
```
![alt text](image/w8.png)

Enable Docker to start automatically:

```bash
sudo systemctl enable docker
```

Check Docker status:

```bash
sudo systemctl status docker
```
![alt text](image/w9.png)


---

### 4. Add EC2 User to Docker Group

Add `ec2-user` to the Docker group:

```bash
sudo usermod -aG docker ec2-user
```
![alt text](image/w10.png)

---

### 5 Pull Docker Images from Docker Hub

This project uses the **MySQL** and **WordPress** images available on Docker Hub.

The images are used as the base for creating the application containers.

You can manually pull the images using:

```bash
docker pull mysql
```

```bash
docker pull wordpress
```

Verify the downloaded images:

```bash
docker images
```

Expected images:

```text
mysql
wordpress
```

> The `docker run` commands used below can also automatically download the required image from Docker Hub if it is not already available locally.

---

### 6 Create MySQL Container

First, create the MySQL container from the MySQL Docker image.

```bash
docker run -d \
--name mydb \
-e MYSQL_ROOT_PASSWORD=root \
-e MYSQL_DATABASE=wordpressdb \
mysql
```

#### Explanation

* `docker run` → Creates and starts a container.
* `-d` → Runs the container in detached mode.
* `--name mydb` → Assigns the container name `mydb`.
* `-e MYSQL_ROOT_PASSWORD=root` → Sets the MySQL root password.
* `-e MYSQL_DATABASE=wordpressdb` → Creates the WordPress database.
* `mysql` → Uses the MySQL image from Docker Hub.

Check the container:

```bash
docker ps
```
![alt text](image/w12.png)
![alt text](image/w13.png)

---

### 7 Create WordPress Container

After creating the MySQL container, create the WordPress container using the WordPress Docker image.

```bash
docker run -d -P \
--name mywordpress \
-e WORDPRESS_DB_HOST=mydb \
-e WORDPRESS_DB_USER=root \
-e WORDPRESS_DB_PASSWORD=root \
-e WORDPRESS_DB_NAME=wordpressdb \
--link mydb:mysql \
wordpress
```

### Explanation

* `docker run` → Creates and starts the container.
* `-d` → Runs the container in the background.
* `-P` → Automatically maps the exposed container port to a host port.
* `--name mywordpress` → Assigns the container name `mywordpress`.
* `WORDPRESS_DB_HOST=mydb` → Specifies the MySQL container as the database host.
* `WORDPRESS_DB_USER=root` → MySQL username.
* `WORDPRESS_DB_PASSWORD=root` → MySQL password.
* `WORDPRESS_DB_NAME=wordpressdb` → WordPress database name.
* `--link mydb:mysql` → Links the WordPress container with the MySQL container.
* `wordpress` → Uses the WordPress image from Docker Hub.

![alt text](image/w14.png)
![alt text](image/w15.png)
---

### 8. Container Communication

The WordPress container needs to communicate with the MySQL container.

This project uses Docker's `--link` option:

```bash
--link mydb:mysql
```

The communication flow is:

```text
WordPress Container
       │
       │ --link
       ▼
MySQL Container
       │
       ▼
wordpressdb
```

The WordPress container connects to the MySQL container using:

```text
WORDPRESS_DB_HOST=mydb
```





---

### 9.  Access WordPress Application

The WordPress container is started with:

```bash
-P
```

This automatically publishes the exposed WordPress port to a host port.

Find the mapped port:

```bash
docker ps
```
 
![alt text](image/w15.png)



In this example, access WordPress using:

```text
http://<EC2-Public-IP>:32768
```

Replace `32768` with the actual port shown by your `docker ps` output.

Make sure the corresponding port is allowed in the EC2 Security Group.
    
![alt text](image/w17.png)
![alt text](image/w18.png)
![alt text](image/w19.png)
![alt text](image/w20.png)

---

#  Project Outcome

Successfully deployed a **containerized WordPress application on AWS EC2 using Docker**.

The project demonstrates hands-on experience with:

* AWS EC2
* Linux administration
* Docker installation
* Docker Hub images
* Docker containers
* MySQL container deployment
* WordPress container deployment
* Environment variables
* Container linking
* Docker port mapping
* Application deployment on AWS

---

##  Key Learning

This project helped build practical knowledge of how Docker images from **Docker Hub** can be used to create and run application containers.

It also demonstrates how multiple containers can work together to deploy a complete application, with **WordPress running in one container and MySQL running in another**.

---

##  Author

**Ankita Jagtap**

Cloud & DevOps Engineer

