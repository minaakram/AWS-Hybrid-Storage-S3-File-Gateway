# AWS Hybrid Storage and Data Migration with S3 File Gateway

## Technical Overview
This project implements a hybrid cloud storage architecture using AWS Storage Gateway. The system establishes a bridge between an on-premises data environment and Amazon S3, enabling seamless data migration and cross-region redundancy. The solution focuses on utilizing S3 File Gateway to provide an NFS-based interface for local servers to interact directly with cloud-native storage.

## Architecture Design
The deployment spans three AWS Regions to demonstrate high availability and disaster recovery:
1. **Source Environment (us-east-1):** Hosts the on-premises Linux server and the File Gateway virtual appliance.
2. **Primary Storage (us-east-2):** The landing zone for migrated data (S3 Source Bucket).
3. **Replication Target (us-west-2):** Destination for Cross-Region Replication (S3 Replica Bucket).

![System Architecture](./screenshots/Architecture%20Diagrams.png)

---

## Key Implementation Stages

### 1. Storage Gateway Deployment
The S3 File Gateway was provisioned on an m5.xlarge EC2 instance to serve as the local cache and protocol translator. This setup ensures low-latency access to frequently used data while maintaining a persistent link to the cloud.

![Gateway Infrastructure](./screenshots/EC2-Instances-Status.png)

### 2. NFS Configuration and Mounting
An NFS file share was created on the gateway and mapped to the primary S3 bucket. The share was then mounted to the Linux instance as a network file system, allowing the server to treat the S3 bucket as a local directory.

![Mount and Migration Status](./screenshots/Data-Migration-Terminal.png)

### 3. Data Migration and Replication
* **Cloud Sync:** 20+ image files were moved from local storage to the NFS mount point.
* **Durability:** Cross-Region Replication (CRR) was enabled between Ohio and Oregon to ensure data availability in case of a regional outage.
* **Optimization:** S3 Lifecycle policies were configured to automate data transition and management.

---

## Verification and Results

The migration was validated by confirming the object count and consistency across regions.

| Metric | Source Region (Ohio) | Destination Region (Oregon) |
| :--- | :--- | :--- |
| **Object Count** | 21 Objects | 21 Objects (Replicated) |
| **Status** | Verified | Synchronized |

### Storage Artifacts:
* **Primary Bucket Storage:**
![Primary Bucket](./screenshots/S3-Primary-Bucket-Objects.png)

* **Replica Bucket Storage:**
![Replica Bucket](./screenshots/S3-Replication-Destination.png)

---

## AWS Services and Technical Components
* **AWS Storage Gateway:** S3 File Gateway.
* **Amazon S3:** Versioning, Cross-Region Replication (CRR), and Lifecycle Policies.
* **Amazon EC2:** Gateway Appliance and Linux host.
* **Networking:** NFS Protocol (Port 2049).

---
*Technical verification of the AWS Storage Gateway Hybrid Architecture lab.*
