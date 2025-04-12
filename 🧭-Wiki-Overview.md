# 🧭 Welcome to the Portfolio Project Wiki

This project is a **production-ready full-stack web application** developed with modern backend and frontend technologies. It demonstrates advanced implementations in DevOps, Cloud, and Security. This documentation acts as both a **technical guide for new developers** and a **professional showcase for adaptability during interviews**.

---

## 🔧 Technologies Used

### 💻 Languages
- **Java** – Core backend logic and Spring Boot services
- **HTML** – Structure and markup of the frontend UI
- **JavaScript** – Dynamic frontend behavior and AJAX navigation
- **CSS** – Styling and responsive layout of the application

### 🧰 Frameworks & Libraries
- **Spring Boot** – Backend service layer and REST APIs
- **Thymeleaf** – Server-side template engine for modular UI
- **OCI SDK** – Oracle Cloud Infrastructure integration for file storage
- **JUnit** – For unit and integration testing across different profiles

### 📦 Tools & Infrastructure
- **Docker & Docker Compose** – Containerization and local-to-production consistency
- **GitHub Actions** – Continuous Integration/Deployment pipeline
- **Docker Hub** – Container image registry
- **Oracle Cloud Infrastructure (OCI)** – Cloud hosting and object storage
- **SSH (via appleboy/ssh-action)** – Remote deployment automation
- **Markdown Rendering** – Used for custom content systems like the Chapter Viewer
- **Content Security Policy** – Security enforcement via headers
- **GitHub Secrets** – Secure token and credential management

---

## ☁️ [Cloud Storage Optimization via OCI SDK Integration](https://github.com/Chase-developer/portfolio/wiki/%E2%98%81%EF%B8%8F-Cloud-Storage-Optimization-via-OCI-SDK-Integration)

Connects directly to Oracle Object Storage using the **OCI SDK**, enabling upload and download of large files using streaming and security token headers. This ensures low server load while maximizing cloud utility.  
> 🔑 Great for scalable cloud-native applications.

---

## ⚙️ [GitHub Actions: Automated Docker Deployment](https://github.com/Chase-developer/portfolio/wiki/%E2%9A%99%EF%B8%8F-GitHub-Actions:-Automated-Docker-Deployment)

Utilizes **GitHub Actions CI/CD pipeline** to build, containerize, and deploy the app automatically whenever changes are pushed to `main`. Uses **Docker Hub** for image storage and **SSH** to trigger server-side `docker-compose`.  
> 🔁 Smooth, hands-free DevOps delivery.

---

## 🐳 [Dockerized Deployment with DevOps Practices](https://github.com/Chase-developer/portfolio/wiki/%F0%9F%90%B3-Dockerized-Deployment-with-DevOps-Practices)

The application stack is containerized using **Docker Compose**, promoting environment parity and modular service design. The wiki explains how `docker-compose.yml` manages services, restarts, and clean pulls.  
> 📦 Consistency across local and production environments.

---

## 📚 [Markdown‐Based Chapter Viewer with Navigation and Dynamic Loading](https://github.com/Chase-developer/portfolio/wiki/%F0%9F%93%9A-Markdown%E2%80%90Based-Chapter-Viewer-with-Navigation-and-Dynamic-Loading)

Implements a lightweight **Markdown-based content system**. Dynamically loads `.md` files with JavaScript for seamless navigation, used here to simulate book chapters or document pages.  
> 📖 Useful for self-hosted knowledge bases or story-driven applications.

---

## 🔐 [Security Measures and Access Controls](https://github.com/Chase-developer/portfolio/wiki/%F0%9F%94%90-Security-Measures-and-Access-Controls)

Focuses on **DevSecOps** best practices:  
- Enforces **Content Security Policy** headers  
- Sanitizes HTTP requests to block malicious input  
- Applies **role-based access control** (RBAC)  
- Uses **SSL/TLS** with a verified domain  
- Secures secrets via **GitHub Secrets**  
> 🛡️ Prevents common web vulnerabilities (XSS, CSRF, injection).

---

## 🧩 [Modular UI with Thymeleaf Fragments](https://github.com/Chase-developer/portfolio/wiki/%F0%9F%A7%A9-Modular-UI-with-Thymeleaf-Fragments)

UI structure is split into **Thymeleaf fragments** for reusability. This includes a layout template with dynamic slots, partials for navbar/footer, and error handling components.  
> 🎨 Makes the HTML structure DRY and scalable.

---

## 🧪 [Profile‐Based Configuration and Testing Strategy](https://github.com/Chase-developer/portfolio/wiki/%F0%9F%A7%AA-Profile%E2%80%90Based-Configuration-and-Testing-Strategy)

Spring Boot profiles (`dev`, `prod`, `test`) are used to cleanly separate environments. Combined with **JUnit testing**, this allows environment-specific behaviors without impacting production.  
> 🔬 Enables confident testing and safe configuration.

---

## 🎯 Purpose of This Wiki

This wiki was written with two goals in mind:

- 👨‍💻 **For new developers** – Learn from real-world systems that balance modularity, scalability, and security.
- 💼 **For interviews** – Showcase project readiness, full-stack competency, and production deployment skills — even without formal work experience.

---

Thanks for visiting! Dive into any page above to explore deeper.

