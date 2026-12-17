# Cloud Lab 6 — Processing Amazon S3 Events Using AWS Lambda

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

In this lab, I built an event-driven serverless workflow using **Amazon S3**, **AWS Lambda**, **AWS IAM**, and **Amazon CloudWatch Logs**:
1. Created an S3 bucket (`my-bucket-533141539214`) in `us-east-1`.
2. Created a Python 3.12 Lambda function (`educative-lambda-function`) using the existing `LabRole` execution role.
3. Configured an S3 **PUT** event trigger so that uploading a file invokes the Lambda function without causing recursive invocations when the function copies objects inside the same bucket.
4. Verified that uploaded files are automatically moved into folders named after their file extension and that file counts are logged to CloudWatch Logs.

---

## Task 1 — Create an S3 Bucket

- **Bucket Name:** `my-bucket-533141539214`
- **Region:** US East (N. Virginia) `us-east-1`

---

## Task 2 — Create a Lambda Function

- **Function Name:** `educative-lambda-function`
- **Runtime:** Python 3.12 (`x86_64`)
- **Execution Role:** `LabRole`
- **Source Code:** [lambda_function.py](lambda_function.py)

---

## Task 3 — Create an S3 Trigger

- **Source:** Amazon S3 (`my-bucket-533141539214`)
- **Event Type:** `PUT` only (prevents recursive invocation because `s3.copy_object` triggers a `Copy` event rather than a `PUT` event)
- **Prefix / Suffix:** Empty

---

## Task 4 — Test the Trigger & Verify CloudWatch Logs

Uploaded files (one at a time, without spaces in filenames) to `my-bucket-533141539214`. The Lambda function automatically moved each file into a folder matching its file extension and logged the counts to CloudWatch Logs.

### 1. Organized S3 Bucket

![01 - S3 Bucket Organized by File Type](images/01-s3-organized.png)

### 2. CloudWatch Logs Output

![02 - CloudWatch Logs](images/02-cloudwatch-logs.png)

---

## Clean Up

- [x] Deleted Lambda function `educative-lambda-function`.
- [x] Emptied and deleted S3 bucket `my-bucket-533141539214`.

---

## Conclusion

In this lab, I configured an S3 `PUT` trigger to invoke an AWS Lambda function (`educative-lambda-function`) with `LabRole`, automatically organizing uploaded objects by file extension and recording per-type file counts in Amazon CloudWatch Logs.
