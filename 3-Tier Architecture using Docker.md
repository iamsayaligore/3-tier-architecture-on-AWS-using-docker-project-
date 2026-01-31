 # 🐳 **AWS  3-Tier Application Deployment Using Docker**

## 📌 Overview

This project demonstrates a *Three-Tier Architecture* using Docker and Nginx.
It includes separate layers for *Web, **Application, and **Database*.

---
## 🧱 Architecture Overview

- *Web Tier*
  - Nginx server
  - Serves static HTML files
- *App Tier*
  - Application logic (future backend services)
- *DB Tier*
  - Database container (to be added)
---

## 🚀 Technologies Used

- Docker
- Nginx
- HTML
- Linux (EC2 / VM)

---

## PART-1 ⚙️ Setup 

---
### Step 1: Switch to root user
    
          sudo -i

### Step 2: Go to ec2-user home directory


       cd /home/ec2-user

### step 3: Create main project directory
   

         mkdir threetier
         ls
         cd threetier

### Step 4: Create Three-Tier folders

         mkdir web app db 
         ls

### Step 5: Create web tier structure


         cd web
         mkdir code config
         ls

![alt text](<Screenshot 2026-01-16 230853.png>)

![alt text](<Screenshot 2026-01-16 231015.png>)


### Step 6: Verify directory structure

         cd..
         tree

![alt text](<Screenshot 2026-01-16 231213.png>)

### Step 7: Create signup.html file

         cd web/code
         vim signup.html

![alt text](<Screenshot 2026-01-16 231556.png>)

- Add code 
   
![alt text](<Screenshot 2026-01-16 231504.png>)

 ## PART-2  🌐 Nginx Setup using Docker

---

### Step 1: Run Nginx Container
     
         docker run -d nginx
         ocker ps

![alt text](<Screenshot 2026-01-16 231717.png>)

 ### Step 2: Access Nginx container 

          docker exec -it 34b /bin/bash
         

 ### Step 3: check default nginx configuration
    
          cd /etc/nginx/conf.d/
          cat default.conf

![alt text](<Screenshot 2026-01-16 232109.png>) 

- copy default.conf file


 ### Step 4: Create custom nginx config
      
           cd /home/ec2-user/threetier/web/config
           vim default.conf

 ![alt text](<Screenshot 2026-01-16 232824.png>)

 - paste default.conf file and change 

 ![alt text](<Screenshot 2026-01-16 235823.png>)

---

## PART-3 ⚙️ Application Tier (PHP)
---
### Step 1: create php backend file
  
         cd /home/ec2-user/threetier/app/code
         vim submit.php

![alt text](<Screenshot 2026-01-17 000328.png>)



---
## PART-4: Database Tier

### Step 1: Create DB files
  
          cd /home/ec2-user/threetier/db
          vim dockerfile

![alt text](<Screenshot 2026-01-17 000546.png>)

![alt text](<Screenshot 2026-01-17 000508.png>)
  

 vim init.sql

![alt text](<Screenshot 2026-01-17 001046.png>)

![alt text](<Screenshot 2026-01-17 000825.png>)

---

## PART-5 Docker-compose setup

---

### Step 1: Create Docker Compose file


         cd /home/ec2-user/threetier
         vim docker-compose.yml

![alt text](<Screenshot 2026-01-17 001250.png>)

### Step 2: Start all services

          docker-compose up -d
          docker ps

![alt text](<Screenshot 2026-01-17 001521.png>)

![alt text](<Screenshot 2026-01-17 001554.png>)

---

## 🌍 Access Application
  
- open Browser and access:

 http://<ec2-public-ip>/signup.html

--- 


##  ✅ Output

 ### Output: Web tier (signup.html)

![alt text](<Screenshot 2026-01-15 132711.png>)

### Output: App tier (Submit.php)

![alt text](<Screenshot 2026-01-15 132601.png>)

### Output: DB tier (init.sql)

![alt text](<Screenshot 2026-01-15 132450.png>)

- Signup page loads successfully

- Nginx container running

- App & DB containers running

- Three-tier architecture deployed using Docke

---


## 🔄 Container Communication

- Frontend forwards requests to Backend using Docker network

- Backend connects to Database using service name as hostname

- No hardcoded IPs are used

---

## 🛑 Stop and Remove Containers

- docker-compose down

---

## 📈 Benefits of 3-Tier Architecture

- Separation of concerns

- Better scalability

- Easier maintenance

- Improved security

---

 ## 📌 Use Cases

- Learning Docker architecture

- DevOps practice projects

- Microservices foundation

- Interview preparation