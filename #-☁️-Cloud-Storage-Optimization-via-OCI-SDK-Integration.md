## 📝 Overview
To ensure the portfolio website remains lightweight and scalable, a custom file management system was implemented using Oracle Cloud Infrastructure (OCI). The primary goal was to offload static assets (e.g., images) from the server instance to a remote Oracle Object Storage bucket. This helps reduce bandwidth usage and processing overhead on the hosting instance, and significantly slims down the Docker image by externalizing bulky resources.

---

## 🛠️ Technical Documentation

### ⚙️ Key Components
- **`OCIStorageService`** – Handles all interactions with the Oracle Object Storage Bucket via the OCI SDK.
- **`ResourceService`** – Manages the tracking and validation of static resources using a `static_index` file.

---

### 📂 File Upload, Update, and Deletion Logic

A centralized tracking system was developed using a file called `static_index`. This file maintains:
- Full path of each uploaded file
- MD5 hash for integrity checks

The system works as follows:

#### ➕ Upload
- If a file is **not found** in `static_index`, it is considered new and uploaded to the bucket.
- The MD5 hash and path are added to the tracking file.

#### 🔁 Update
- If a file **exists in the index**, its current MD5 hash is compared with the one in the index.
- If there's a mismatch, the file is re-uploaded to ensure the latest version is stored.

#### ➖ Deletion
- The system queries the bucket for the current list of stored objects.
- Any object **not found** in the `static_index` is treated as outdated and deleted.
- This serves as a form of hygiene and reduces the chance of unused files becoming potential attack surfaces.

---

### 🔐 Pre-Auth URL Refreshing

To demonstrate automated cloud resource handling, a system was also developed to **refresh pre-authenticated URLs every 23 hours**. While not strictly necessary for functionality, this feature showcases end-to-end lifecycle management of cloud-hosted assets, highlighting the ability to work with expiring cloud tokens and secure access.

---

## ✅ Benefits

- Reduces bandwidth and CPU usage on the server
- Keeps Docker images lightweight
- Automatically maintains consistency between local assets and cloud storage
- Removes stale or orphaned files, improving security
- Demonstrates real-world experience working with cloud SDKs and resource lifecycle management
