# AWS 3-Tier Web Application

## Project Overview

This project demonstrates a production-style 3-tier web application deployed on AWS.  
The architecture separates the presentation layer, application layer, and database layer to ensure scalability, security, and high availability.

The system uses an Application Load Balancer to distribute traffic across web servers.  
The web tier communicates with an application tier built using Node.js, which securely connects to an Amazon RDS MySQL database.

---

## Architecture
<img width="1722" height="980" alt="architecture" src="https://github.com/user-attachments/assets/ac1ec094-065b-4116-96a8-b5a8b926fed8" />


---

## Technologies Used

- Amazon EC2
- Application Load Balancer (ALB)
- Amazon RDS (MySQL 8)
- VPC with Public & Private Subnets
- Node.js & Express
- PM2 Process Manager
- Apache Web Server
- Security Groups & Target Groups

---

## API Endpoint

### GET /transaction

Returns transaction records stored in the database.

### Sample Response

```json
{
  "result": [
    {
      "id": 1,
      "amount": 400,
      "description": "groceries"
    }
  ]
}

## 📸 Proof of Deployment

### EC2 Running
<img width="2394" height="1360" alt="app-ec2" src="https://github.com/user-attachments/assets/befdac29-a2d3-492d-bd29-676baa33e7b2" />
<img width="2394" height="1360" alt="web-ec2" src="https://github.com/user-attachments/assets/cfbaa5d7-6d19-4438-9fc6-fc093ee33d03" />

### RDS Instance
<img width="2394" height="1360" alt="rds" src="https://github.com/user-attachments/assets/c1177b16-580e-4aee-926d-b9de31d632b0" />

### Load Balancer
<img width="2394" height="1360" alt="app-lb" src="https://github.com/user-attachments/assets/275d0db0-8fc2-429c-a141-9eadbacf0047" />
<img width="2394" height="1360" alt="web-lb" src="https://github.com/user-attachments/assets/fff15d20-2204-46f1-b336-60a86c5f4c97" />

### Target Group
<img width="2394" height="1360" alt="target-groups" src="https://github.com/user-attachments/assets/1abaa4f7-57be-48e0-bfad-36533b9133d9" />

### VPC
<img width="2394" height="1360" alt="vpc" src="https://github.com/user-attachments/assets/03e64aca-da15-448b-b29a-e1beb4554dfa" />

### Subnets
<img width="2394" height="1360" alt="subnet" src="https://github.com/user-attachments/assets/ca580be0-c1a1-4606-aaa6-3e9f4fd49749" />

### Web Response
<img width="2404" height="1534" alt="webapp" src="https://github.com/user-attachments/assets/f5743670-b594-4f7a-8e2e-949d043e69bf" />





  
