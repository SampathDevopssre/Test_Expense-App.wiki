STEP 0------------Done

AWS Billing Protection
       ↓
STEP 1 (which regions is best to use for reduce cost )--us-east-1 — N. Virginia (Best for your project) or us-east-2 — Ohio Good alternative.
Reasons:
Huge AWS service availability.
Excellent for DevOps practice.
Many tutorials/examples use us-east-1.
Good availability of EC2 instance types.
Generally one of the regions worth considering for lower-cost non-production workloads. AWS specifically gives us-east-1 as an example of a lower-cost choice for development/test workloads.
It has 6 Availability Zones currently, which is useful when we later build your HA architecture.

Resources to create
    ● VPC only

Name tag
    expense-dev-vpc

IPv4 CIDR
    10.0.0.0/16

IPv6 CIDR block
    ● No IPv6 CIDR block

Tenancy
    Default

VPC encryption control
    ● None
=================================================================================================================================================
Create VPC
10.0.0.0/16
       ↓
STEP 2
Create Subnets
       ↓
STEP 3
Internet Gateway
       ↓
STEP 4
Route Table
       ↓
STEP 5
Security Groups
       ↓
STEP 6
Create 3 EC2
       ↓
STEP 7
Configure MySQL
       ↓
STEP 8
Configure NodeJS
       ↓
STEP 9
Configure Nginx
       ↓
STEP 10
Test Expense-App
       ↓
STEP 11
Terraform everything
       ↓
STEP 12
Jenkins