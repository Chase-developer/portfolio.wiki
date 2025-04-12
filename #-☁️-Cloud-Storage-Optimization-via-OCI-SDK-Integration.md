## 📝 Overview  
To streamline and maintain the UI structure of the portfolio website, the HTML layout is broken down into modular Thymeleaf fragments. This allows for easier development, consistent design, and reuse of standard components like headers, footers, and scripts across all pages. It also makes updating global UI elements more efficient and organized.

---

## 🛠️ Technical Documentation

### ⚙️ Key Fragment Components
- **`head-content`** – Defines the page's `<meta>` and links to required CSS stylesheets.
- **`header-nav`** – Navigation bar with internal page links, logo, and social icons (LinkedIn/GitHub).
- **`contact`** – A bottom contact section with a simple message and email.
- **`footer-script`** – General-purpose JavaScript imports for UI effects and animations.
- **`markdown-script`** – Additional scripts for markdown rendering, toggles, and navigation.
- **`sync-button(text)`** – A reusable animated button with hover effects and layered text.

---

### 🧱 Fragment Usage Examples

Fragments are included in Thymeleaf templates using the `th:replace` attribute:

```html
<div th:replace="fragments :: header-nav"></div>
```

They can also be parameterized, like:

```html
<div th:replace="fragments :: sync-button('Submit')"></div>
```

---

### 🧩 Layout Features

- **Responsive Top Navigation**:  
  Contains page links and social icons. A hamburger menu toggle is provided for smaller screens using `#menu-toggle`.

- **Web Info Badge**:  
  Displays server-related metadata like Oracle Cloud integration, AWS hosting info, SSL badge, and a dynamic views counter.

- **Modular Script Imports**:  
  Scripts are separated by function: UI animation, markdown rendering, or user interaction, allowing you to load only what's necessary per page.

---

### 🗂️ Folder Structure

Fragments are stored inside the standard Thymeleaf `templates` directory:

```
src  
└── main  
    └── resources  
        └── templates  
            └── fragments.html
```

---

## ✅ Benefits

- ♻️ **Reusability** – Centralized components reduce HTML duplication.
- 🧹 **Clean Code** – Easier to read, maintain, and extend.
- 🛡️ **Infrastructure Display** – Clearly communicates backend features to users.
- 📱 **Mobile-Friendly** – Built-in support for responsive navigation.

---

