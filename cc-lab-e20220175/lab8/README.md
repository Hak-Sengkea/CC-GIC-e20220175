# Cloud Lab 8 — Getting Started with Cost Estimation

| Item | Details |
|---|---|
| **Student Name** | Hak Sengkea |
| **Student ID** | `e20220175` |
| **Course** | GICI5CC — Introduction to Cloud Computing (2025–2026) |
| **Instructor** | Heng Rathpisey |
| **Region Estimated** | US West (Oregon) `us-west-2` |
| **Date Completed** | 2026-12-17 |
| **Public Estimate Link** | https://calculator.aws/#/estimate?id=269ec993cf8f168b3cfef96f0261cac327ca4fb1 |
| **Exported CSV** | [estimate.csv](estimate.csv) |

---

## Overview & Objectives

In this lab, I used **AWS Pricing Calculator** to estimate the 12-month cost of a three-tier web application hosted in **US West (Oregon)**:
1. **Elastic Load Balancing (`LoadBalancer`):** 1 Application Load Balancer (`0.36 GB/hr` EC2 processed bytes, `100` new connections/sec, `3 min` duration, `400` req/sec, `20` rule evaluations/req).
2. **Amazon EC2 (`EC2`):** Linux `t4g.small` (On-Demand, Daily spike traffic Monday–Friday, baseline `1` / peak `2` instances), `30 GB` `gp3` EBS storage, `50 GB/mo` inbound internet data transfer, `200 GB/mo` outbound internet data transfer.
3. **Amazon RDS for MySQL (`Database`):** 1 `db.m6g.large` Multi-AZ instance with `100 GB` `gp2` storage.
4. Reviewed the total 12-month summary, exported the estimate to [estimate.csv](estimate.csv), and generated a public share link.

---

## Task 1 & 2 — Services Added & Configured

### 1. All Three Services in My Estimate

![01 - Services Added](images/01-services-added.png)

### 2. Elastic Load Balancing (Application Load Balancer)

![02 - Load Balancer Configuration](images/02-load-balancer.png)

### 3. Amazon EC2 Configuration

![03 - EC2 Configuration](images/03-ec2.png)

---

## Task 3 — Review Summary & CSV Export

### 4. Estimate Summary

![04 - Estimate Summary](images/04-summary.png)

### 5. CSV Export

![05 - CSV Export](images/05-csv-export.png)

---

## Task 4 — Save & Share Estimate

### 6. Share Dialog & Public Link

![06 - Share Link](images/06-share-link.png)

---

## Conclusion

Using AWS Pricing Calculator, I modeled a three-tier AWS architecture (ALB + EC2 + Multi-AZ RDS for MySQL), reviewed the projected 12-month cost breakdown, exported the estimate as a CSV ([estimate.csv](estimate.csv)), and shared it via a public link.
