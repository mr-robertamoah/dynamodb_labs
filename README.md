# DynamoDB Student Records Demo

## Overview

This repository provides step-by-step instructions for a comprehensive DynamoDB demo using the AWS Management Console, showcasing a StudentRecords database. The demo covers creating a table, adding a Global Secondary Index (GSI), performing querying and scanning operations (including PartiQL), enabling Point-in-Time Recovery (PITR), and cleaning up resources.

## Table of Contents
- [DynamoDB Student Records Demo](#dynamodb-student-records-demo)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Objectives](#objectives)
  - [Prerequisites](#prerequisites)
  - [Setup](#setup)
  - [Demo Instructions](#demo-instructions)
    - [Step 1: Create a Table and Global Secondary Index](#step-1-create-a-table-and-global-secondary-index)
      - [Create the StudentRecords Table](#create-the-studentrecords-table)
      - [Create a Global Secondary Index (GSI)](#create-a-global-secondary-index-gsi)
    - [Step 2: Add Items to the Table](#step-2-add-items-to-the-table)
      - [Create Sample Student Records](#create-sample-student-records)
    - [Step 3: Querying and Scanning Operations](#step-3-querying-and-scanning-operations)
      - [Run a Query (Primary Key-based)](#run-a-query-primary-key-based)
      - [Run a Scan Operation](#run-a-scan-operation)
      - [Edit an Item](#edit-an-item)
    - [Step 4: PartiQL Operations](#step-4-partiql-operations)
      - [Query Using Table's Composite Key](#query-using-tables-composite-key)
      - [Query Using Global Secondary Index](#query-using-global-secondary-index)
    - [Step 5: Enable Point-in-Time Recovery (PITR)](#step-5-enable-point-in-time-recovery-pitr)
    - [Step 6: Clean Up Resources](#step-6-clean-up-resources)
  - [Example Outputs](#example-outputs)
    - [Query Result (S101's courses)](#query-result-s101s-courses)
    - [GSI PartiQL Result (Mathematics by Grade)](#gsi-partiql-result-mathematics-by-grade)
  - [Notes](#notes)
    - [Table Structure](#table-structure)
    - [Operations Demonstrated](#operations-demonstrated)
    - [Cost Considerations](#cost-considerations)
    - [Key Learning Points](#key-learning-points)
  - [Architecture Overview](#architecture-overview)

## Objectives

- Understand how to use DynamoDB with a simple Student Records database
- Perform the following tasks in the AWS Console:
  - Create a table and a Global Secondary Index (GSI)
  - Add sample data to the table
  - Execute querying and scanning operations on the table and index
  - Use PartiQL for SQL-like queries
  - Enable Point-in-Time Recovery (PITR)
  - Clean up resources to avoid charges

## Prerequisites

- **AWS Account**: Access to the AWS Management Console with DynamoDB permissions (`dynamodb:*`)
- **Browser**: Modern browser (e.g., Chrome, Firefox) for accessing the AWS Console
- **Optional**: Basic familiarity with DynamoDB concepts (tables, keys, indexes)

## Setup

1. Log in to the AWS Management Console
2. Ensure your IAM user/role has permissions for DynamoDB (`dynamodb:*`)
3. Set your region (e.g., us-east-1) in the top-right corner of the console

## Demo Instructions

### Step 1: Create a Table and Global Secondary Index

#### Create the StudentRecords Table

1. **Open DynamoDB**: In the AWS Console, search for "DynamoDB" in the top search bar and select it
2. **Create a Table**: 
   - Navigate to Tables → Click **Create table**
   - **Table name**: Enter `StudentRecords`
   - **Partition key**: Enter `StudentId` (Type: String)
   - **Sort key**: Enter `CourseName` (Type: String)
   - Select **Use default settings** → Click **Create table**
   - Wait ~10 seconds, refreshing until Status = Active

![Table Creation](screenshots/01%20Creation%20of%20table.png)

#### Create a Global Secondary Index (GSI)

3. **Create GSI**:
   - Open the `StudentRecords` table
   - Go to **Indexes** tab → Click **Create index**
   - **Partition key**: Enter `CourseName` (Type: String)
   - **Sort key**: Enter `Grade` (Type: Number)
   - **Index name**: Enter `CourseGrades-GSI`
   - Leave default settings → Click **Create index**
   - Wait ~10-20 seconds until GSI Status = Active

![Global Secondary Index Creation](screenshots/02%20Creation%20of%20global%20secondary%20index.png)

**Note**: The table uses a composite primary key (StudentId + CourseName) for student-specific queries. The GSI enables queries by CourseName and Grade.

### Step 2: Add Items to the Table

#### Create Sample Student Records

1. In the `StudentRecords` table, go to **Items** tab → Click **Create item**
2. Add the following three items:

**Item 1:**
- `StudentId`: `S101` (String)
- `CourseName`: `Mathematics` (String)
- `Grade`: `85` (Number)
- `Attendance`: `90` (Number)
- `Credits`: `3` (Number)

**Item 2:**
- `StudentId`: `S102` (String)
- `CourseName`: `Mathematics` (String)
- `Grade`: `92` (Number)
- `Attendance`: `95` (Number)
- `Credits`: `3` (Number)

**Item 3:**
- `StudentId`: `S101` (String)
- `CourseName`: `Physics` (String)
- `Grade`: `88` (Number)
- `Attendance`: `85` (Number)
- `Credits`: `4` (Number)

3. Click **Save** after each item
4. Confirm all items appear in the Items tab

![Adding Items to Table](screenshots/03%20Adding%203%20items%20to%20table.png)

### Step 3: Querying and Scanning Operations

#### Run a Query (Primary Key-based)

1. Go to **Explore table items** → Select `StudentRecords` → Click **Query**
2. Enter **Partition key**: `StudentId = S101`
3. Click **Run** → View all courses for student S101 (Mathematics, Physics)

![Query Operation](screenshots/04%20Run%20query.png)

#### Run a Scan Operation

1. Go to **Explore table items** → Select `StudentRecords` → Click **Scan**
2. Add filter: `Grade > 90` (Number)
3. Click **Run** → View students with grades above 90 (S102 in Mathematics)

![Scan Operation](screenshots/05%20Run%20scan.png)

#### Edit an Item

1. In **Items** tab, select the item: `StudentId = S101`, `CourseName = Mathematics`
2. Click **Actions** → **Edit** → Change Grade to `88`
3. Click **Save** → Confirm the update in the Items tab

### Step 4: PartiQL Operations

#### Query Using Table's Composite Key

1. Go to **PartiQL editor** in the DynamoDB console
2. Run query for table:
```sql
SELECT * FROM "StudentRecords" WHERE "StudentId" = 'S101';
```
→ Returns all courses for S101

![PartiQL Query using Composite Index](screenshots/06%20Run%20PartiQL%20query%20using%20composite%20index.png)

#### Query Using Global Secondary Index

3. Run query for GSI:
```sql
SELECT CourseName, Grade, StudentId
FROM "StudentRecords"."CourseGrades-GSI"
WHERE CourseName = 'Mathematics'
ORDER BY Grade DESC;
```
→ Returns students in Mathematics ranked by grade (S102: 92, S101: 88)

![PartiQL Query using GSI](screenshots/07%20Run%20PartiQL%20query%20using%20GSI.png)

### Step 5: Enable Point-in-Time Recovery (PITR)

1. In DynamoDB, select the `StudentRecords` table
2. Go to **Backups** tab → Click **Edit**
3. Check **Enable Point-in-time recovery (PITR)** → Click **Save**
4. Confirm PITR status = On (enables continuous backups for 35 days)

![Enable PITR](screenshots/08%20Enable%20PITR.png)

### Step 6: Clean Up Resources

1. In DynamoDB, select the `StudentRecords` table
2. Click **Actions** → **Delete table**
3. Type `confirm` in the prompt → Click **Delete**
4. Wait ~10 seconds and verify the table is deleted (no longer listed in Tables)

## Example Outputs

### Query Result (S101's courses)
```json
[
    {
        "StudentId": "S101",
        "CourseName": "Mathematics",
        "Grade": 88,
        "Attendance": 90,
        "Credits": 3
    },
    {
        "StudentId": "S101",
        "CourseName": "Physics",
        "Grade": 88,
        "Attendance": 85,
        "Credits": 4
    }
]
```

### GSI PartiQL Result (Mathematics by Grade)
```json
[
    {
        "CourseName": "Mathematics",
        "Grade": 92,
        "StudentId": "S102"
    },
    {
        "CourseName": "Mathematics",
        "Grade": 88,
        "StudentId": "S101"
    }
]
```

## Notes

### Table Structure
- **Primary Key**: Composite key (StudentId + CourseName) for student-specific queries
- **GSI**: (CourseName + Grade) for course-grade rankings and filtering

### Operations Demonstrated
- **Query**: Fetch specific student courses using primary key
- **Scan**: Find high-performing students using filters
- **Update**: Modify student grades
- **PartiQL**: SQL-like queries for both table and GSI operations
- **PITR**: Continuous backups for data recovery

### Cost Considerations
- Uses DynamoDB free tier (25GB storage, 25 RCUs/WCUs)
- Remember to clean up resources to avoid ongoing charges

### Key Learning Points
1. **Composite Keys**: Enable efficient querying for hierarchical data
2. **Global Secondary Indexes**: Provide alternative query patterns
3. **PartiQL**: Offers familiar SQL-like syntax for DynamoDB operations
4. **PITR**: Provides continuous backup without performance impact
5. **Scan vs Query**: Query is more efficient for known key values, Scan examines all items

## Architecture Overview

```
StudentRecords Table
├── Primary Key: StudentId (PK) + CourseName (SK)
├── Attributes: Grade, Attendance, Credits
└── GSI: CourseGrades-GSI
    ├── Partition Key: CourseName
    ├── Sort Key: Grade
    └── Projected Attributes: StudentId, Grade, CourseName
```

This demo showcases essential DynamoDB operations and best practices for designing NoSQL databases with efficient query patterns.
