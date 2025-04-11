## 📝 Overview

To streamline deployment and maintain a secure, scalable infrastructure, the portfolio website is containerized using Docker and orchestrated with `docker-compose`. The built image is hosted on a **private Docker Hub repository**, which allows it to be pulled securely into the compute instance.

Spring Boot profiles were leveraged to isolate production-specific settings from development, enabling a clean and robust deployment pipeline.

> ⚠️ **Note:** All sensitive file names shown below have been replaced with placeholders (e.g., `<oci_key>`, `<env_file>`) for clarity and security. Actual file names are different in the live system.

---

## 🧾 Folder Structure

The `docker-compose.yaml` file resides inside a subfolder (`docker/`). To allow it to mount required files from the project root or sibling directories, **relative pathing (`../`)** is used.

This makes file organization modular, easy to manage, and more readable when using tools like the `tree` command.

Here's a redacted structure of the project:
```
portfolio 
├── bin 
├── config 
│ ├── <certificate_bundle> 
│ ├── <certificate_crt> 
│ ├── <certificate_csr> 
│ ├── <private_key_file> 
│ ├── <keystore_file> 
│ ├── <oci_config> 
│ └── <oci_key> 
├── data 
│ └── statistics 
└── docker 
  └── docker-compose.yaml
```
---


## 🛠️ Docker Compose Breakdown

### 🧾 `docker-compose.yml`

Here’s a breakdown of the Docker Compose setup used for production deployment:

- `image: chasedeveloper/portfolio:latest`  
  The application image is pulled from a **private Docker Hub repo**.

- `ports: 443:443`  
  Exposes the container's HTTPS port (443) directly to the host, aligned with the Spring Boot `prod` profile.

- `volumes:`  
  - `../data/statistics:/app/statistics`  
    Mounts a persistent directory to store **runtime statistics**.
  
  - `../config/<keystore_file>:/app/<keystore_file>`  
    Required for enabling HTTPS with a trusted keystore.
  
  - `../config/<keystore_file>:/root/.keystore`  
    Workaround for an **obscure bug** where the JVM fails to detect the keystore unless mounted here.

  - `../config/<env_file>:/app/<env_file>`  
    Contains **environment variables and sensitive secrets**, such as API tokens and SMTP credentials.

  - `../config/<oci_config>:/app/<oci_config>`  
    Mounts the **Oracle Cloud Infrastructure configuration** used by the OCI SDK.

  - `../config/<oci_key>:/app/<oci_key>`  
    Mounts the **private key** required for OCI SDK authentication.

- `environment:`  
  - `SPRING_PROFILES_ACTIVE=prod`  
    Ensures the application loads **production-only configuration** for things like port, file paths, and logging.

- `command:`  
  Runs the Spring Boot JAR file inside the container using Java.

---

## 🔧 Profile-Based Configuration

Using the `prod` Spring Boot profile ensures that production configuration is completely separated from local development. This includes:
- HTTPS port configuration
- Secure mail/SMTP credentials
- Production API endpoints
- Cloud-specific setup (e.g., OCI file sync)

---

## ✅ Key Benefits

- 💾 **Persistent Storage**: Keeps runtime-generated statistics even after container restarts.
- 🔐 **Security via Separation**: Sensitive data like keys and tokens are handled outside the image via mounted volumes.
- 🚀 **Fast & Consistent Deployment**: Easy to deploy on any OCI instance with Docker pre-installed.
- 🛡️ **Reduced Risk**: Local and production environments are isolated via Spring Boot profiles.
- ☁️ **Cloud Integration**: OCI SDK files are securely mounted for automated remote file handling.

