# Cloud Lab 5 — AWS Database Lab Report

| Item | Details |
|---|---|
| **Student Name** | Hak Sengkea |
| **Student ID** | `e20220175` |
| **Learner Lab User** | `voclabs/user5668000=HAK_SENGKEA` |
| **Course** | GICI5CC — Introduction to Cloud Computing (2025–2026) |
| **Instructor** | Heng Rathpisey |
| **Region** | US East (N. Virginia) `us-east-1` |

---

## Overview & Objectives

In this lab, I deployed a full-stack social media web application (Vite/React frontend + FastAPI backend) on **Amazon EC2** and integrated it with multiple AWS storage and database services:
1. **Security Group (`aws-database-options-security-group`):** Configured inbound rules for SSH (`22`), FastAPI backend (`8000`), and Vite frontend (`5173`).
2. **EC2 Instance (`aws-database-options-lab-instance`):** Launched an Ubuntu Server 24.04 LTS `t2.micro` instance with User Data to install Node.js, Python, FastAPI, Boto3, and the `DatabaseOptions` application.
3. **Amazon S3 (`clab-imagestore-e20220175`):** Created a public-read S3 bucket with a bucket policy (`s3:GetObject`) to store uploaded post media files.
4. **Amazon RDS for MySQL (`aws-dbo-sql`):** Created a MySQL DB instance (`db.t4g.small`, `20 GiB gp2`) and created the `user_post` table in `educative_db`.
5. **Amazon Aurora MySQL (`aws-dbo-aurora`):** Created a Provisioned Aurora MySQL cluster (`db.t4g.medium`) and created the `users` table in `educative_db`.
6. **Amazon DynamoDB (`posts`):** Created a NoSQL table with partition key `post_id` (`String`) to store post titles, content, and optional S3 media URLs.
7. **Application Integration:** Configured `axiosConfig.js` and `backend.py`, started the app, and verified user signup, login, and post creation.

---

## Task 1 — Create a Security Group

Created `aws-database-options-security-group` in the default VPC with inbound rules for:
- **SSH** (TCP port `22`) from `0.0.0.0/0` (`Anywhere-IPv4`)
- **Custom TCP** (port `8000`) from `0.0.0.0/0` (`Anywhere-IPv4`)
- **Custom TCP** (port `5173`) from `0.0.0.0/0` (`Anywhere-IPv4`)

![01 - Security Group](images/01-security-group.png)

---

## Task 2 — Launch an EC2 Instance

Launched `aws-database-options-lab-instance` using **Ubuntu Server 24.04 LTS (64-bit x86)**, instance type **`t2.micro`**, **`8 GiB gp3`** EBS root volume, attached **`aws-database-options-security-group`**, and bootstrapped the environment via User Data.

![02 - EC2 Instance Running](images/02-ec2-running.png)

---

## Task 3 — Create an S3 Bucket

Created S3 bucket `clab-imagestore-e20220175` with **Block all public access** turned off and attached a bucket policy allowing public `s3:GetObject` access to `<ARN>/*`.

![03 - S3 Bucket Permissions](images/03-s3-bucket.png)

---

## Task 4 — Create an RDS DB Instance & `user_post` Table

Created a Single-AZ MySQL DB instance `aws-dbo-sql` (`db.t4g.small`, `20 GiB gp2`, initial database `educative_db`, Enhanced Monitoring disabled, connected to `aws-database-options-lab-instance` with security group `DatabaseSG`).

- **RDS Endpoint:** `aws-dbo-sql.cdzehw0nfhjo.us-east-1.rds.amazonaws.com`

Connected from the EC2 instance via `mysql -h <endpoint> -P 3306 -u admin -p` and created the `user_post` table in `educative_db`:

```sql
USE educative_db;
CREATE TABLE user_post (
    id VARCHAR(255) PRIMARY KEY,
    username VARCHAR(255)
);
```

![04 - RDS MySQL Instance](images/04-rds-sql.png)

---

## Task 5 — Create an Aurora DB Instance & `users` Table

Created a Provisioned Aurora (MySQL Compatible) cluster `aws-dbo-aurora` (`db.t4g.medium`, initial database `educative_db`, Enhanced Monitoring disabled, connected to `aws-database-options-lab-instance`).

- **Aurora Writer Endpoint:** `aws-dbo-aurora.cluster-cdzehw0nfhjo.us-east-1.rds.amazonaws.com`
- **Aurora Reader Endpoint:** `aws-dbo-aurora.cluster-ro-cdzehw0nfhjo.us-east-1.rds.amazonaws.com`

Connected to the writer endpoint from EC2 and created the `users` table in `educative_db`:

```sql
USE educative_db;
CREATE TABLE users (
    email VARCHAR(255) PRIMARY KEY,
    username VARCHAR(255),
    password VARCHAR(255)
);
```

![05 - Aurora MySQL Cluster](images/05-aurora-cluster.png)

---

## Task 6 — Create a DynamoDB Table

Created a DynamoDB table named `posts` with partition key `post_id` (`String`).

![06 - DynamoDB Table](images/06-dynamodb-table.png)

---

## Task 7 — Configure & Start the Application

Updated `/DatabaseOptions/socialmedia/src/Pages/axiosConfig.js` with the EC2 public IP (`http://<Public_IP>:8000`) and updated `/DatabaseOptions/backend.py` with the Aurora writer/reader endpoints, RDS endpoint, S3 bucket name, and Learner Lab temporary credentials (redacted).

Started the application from `/DatabaseOptions/socialmedia` with `npm start` inside the Python virtual environment.

### 7.1 Application Started in EC2 Terminal

![07 - Application Start](images/07-app-start.png)

### 7.2 Application in Browser

![08 - Application in Browser](images/08-app-browser.png)

### 7.3 Final Infrastructure Collage

![09 - Final Infrastructure](images/09-final-infrastructure.png)

### 7.4 Signup / Login & Sample Post

![10 - Signup and Sample Post](images/10-signup-post.png)

---

## Errors and Troubleshooting

1. **Wrong AMI on initial EC2 launch:** The first instance was launched with Amazon Linux 2023 instead of Ubuntu Server 24.04 LTS, so the `apt`-based User Data script did not install `/DatabaseOptions`. Resolved by launching a new Ubuntu Server 24.04 LTS `t2.micro` instance with the User Data script.
2. **Learner Lab session token & session restart:** Added `SESSION_TOKEN` (`aws_session_token`) to both `boto3.Session` and `boto3.client('s3', ...)` in `backend.py`, and refreshed the temporary credentials and EC2 public IP in `axiosConfig.js` after the Learner Lab session restarted.
3. **Aurora connection timeout from new EC2 instance:** After launching the new Ubuntu instance, `/signup` failed with a timeout connecting to `aws-dbo-aurora` on port `3306`. Resolved by using **Set up EC2 connection** on the Aurora cluster to attach the required security group rules between EC2 and Aurora.

---

## Conclusion

In this lab, I successfully deployed a multi-database social media application on AWS, combining **Amazon Aurora MySQL** for user authentication data, **Amazon RDS for MySQL** for user-post relational mappings, **Amazon DynamoDB** for flexible NoSQL post content, and **Amazon S3** for media object storage, all hosted behind an **EC2** instance with properly configured security groups.
