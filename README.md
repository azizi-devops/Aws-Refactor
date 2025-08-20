# Prerequisites
#
- JDK 11 
- Maven 3 
- MySQL 8

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql
######################################################################
# Re-Architecting Multi-Tier Web Application on AWS Cloud
![Architecture](images/arch.png)
This project focuses on **re-architecting and deploying a multi-tier Java web application** on **AWS Cloud**.  
It follows best practices for scalability, modularity, and security by using managed AWS services for backend components and Elastic Beanstalk for deployment.

---

## 🧭 Deployment Workflow

Below is the **step-by-step deployment plan**:

### 🔑 1. Login to AWS Account
Access the AWS Management Console to begin the infrastructure setup.

### 🔐 2. Create Key Pair (Optional)
Generate a key pair to allow SSH login to Elastic Beanstalk EC2 instances if needed.

### 🔒 3. Create Security Group for Backend Services
- Named: **backend-sg**
- Used for:
  - **Amazon RDS**
  - **Amazon ElastiCache**
  - **Amazon RabbitMQ (Amazon MQ)**

### 🗄️ 4. Create Backend Services
Provision the following AWS managed services:
- ✅ **Amazon RDS** – Relational Database (e.g., MySQL or PostgreSQL)
- ✅ **Amazon ElastiCache** – In-memory cache (e.g., Memcached or Redis)
- ✅ **Amazon RabbitMQ (Amazon MQ)** – Messaging broker

### 🌿 5. Create Elastic Beanstalk Environment
Deploy the Java application using **AWS Elastic Beanstalk** which manages:
- Auto-scaling
- Load balancing
- Health monitoring

### 🔄 6. Update Security Groups
- Allow **traffic from Elastic Beanstalk SG** to backend-sg.
- Allow **internal traffic** between backend services (RDS, MQ, ElastiCache).

### 🖥️ 7. Launch EC2 Instance for DB Initialization
- Use a Bastion or temporary EC2 instance in a public subnet.
- SSH into the instance.

### 🧰 8. Initialize RDS Database
- Connect to RDS from EC2.
- Create necessary tables and seed data.

### 🔐 9. Add HTTPS Listener to Elastic Load Balancer
- Add **port 443 listener** to the Beanstalk ELB.
- Attach **SSL certificate** (via ACM).

### ⚙️ 10. Update Application Configuration
- Update `application.properties` (or `.yml`) with:
  - RDS endpoint
  - MQ broker URL
  - ElastiCache endpoint
  - Credentials (preferably stored in Parameter Store or Secrets Manager)

### 📦 11. Build Artifact
- Run:
  ```bash
  mvn clean install


