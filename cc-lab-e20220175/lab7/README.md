# Cloud Lab 7 — Developing RESTful Microservices with API Gateway and DynamoDB

| Item | Details |
|---|---|
| **Student Name** | Hak Sengkea |
| **Student ID** | `e20220175` |
| **Learner Lab User** | `voclabs/user5668000=HAK_SENGKEA` |
| **Course** | GICI5CC — Introduction to Cloud Computing (2025–2026) |
| **Instructor** | Heng Rathpisey |
| **Region** | US East (N. Virginia) `us-east-1` |
| **Date Completed** | 2026-12-17 |

---

## Overview & Objectives

In this lab, I built a serverless RESTful microservice using **Amazon API Gateway** directly integrated with **Amazon DynamoDB** (no EC2 server or Lambda function in between), using `LabRole` for IAM permissions and **AWS CloudShell** for Python testing:
1. Created the `Fruits` DynamoDB table with partition key `Name` (`String`) and sort key `Color` (`String`), and populated it with `populate_table.py`.
2. Created the `FruitsAPI` REST API with resources `/fruit` (`POST`) and `/fruit/{name}` (`GET`).
3. Configured direct DynamoDB integrations (`GetItem` and `PutItem`) using request parameters, the `AddFruit` JSON Schema model, and Velocity mapping templates.
4. Deployed the API to stage `v1` and tested both endpoints from CloudShell using `get_fruit.py` and `add_fruit.py`.

---

## Part A — DynamoDB Table (`Fruits`)

- **Table Name:** `Fruits`
- **Partition Key:** `Name` (`String`)
- **Sort Key:** `Color` (`String`)
- **Population Script:** [populate_table.py](populate_table.py)

### 1. DynamoDB Table Active

![01 - DynamoDB Table](images/01-dynamodb-table.png)

### 2. Table Items Populated

![02 - DynamoDB Items](images/02-dynamodb-items.png)

---

## Part B — REST API (`FruitsAPI`)

- **API Name:** `FruitsAPI` (Regional REST API)
- **Execution Role:** `arn:aws:iam::533141539214:role/LabRole`
- **Resources & Methods:**
  - `POST /fruit` → DynamoDB `PutItem` with model `AddFruit` and JSON mapping template
  - `GET /fruit/{name}?color=<color>` → DynamoDB `GetItem` with required query parameter `color` and JSON mapping template

### 3. API Resources Tree

![03 - API Resources](images/03-api-resources.png)

### 4. GET Integration Request & Mapping Template

![04 - GET Mapping Template](images/04-get-mapping-template.png)

---

## Part C — Deploy & Test (`v1`)

- **Stage:** `v1`
- **Invoke URL:** `https://1y8xf4jga4.execute-api.us-east-1.amazonaws.com/v1`
- **Test Scripts:** [get_fruit.py](get_fruit.py) and [add_fruit.py](add_fruit.py)

### 5. Stage `v1` & Invoke URL

![07 - Stage v1](images/07-stage.png)

### 6. GET `/fruit/{name}` Request

![06 - GET Request](images/06-get-request.png)

### 7. POST `/fruit` Request (Add Grapes)

![05 - POST Request](images/05-post-request.png)

---

## Clean Up

- [x] Deleted REST API `FruitsAPI` in API Gateway.
- [x] Deleted DynamoDB table `Fruits`.

---

## Conclusion

In this lab, I built and deployed a serverless REST API (`FruitsAPI`) in Amazon API Gateway integrated directly with Amazon DynamoDB (`Fruits`) via IAM (`LabRole`), request models, and VTL mapping templates, and verified both `GET` and `POST` operations against the deployed `v1` stage.
