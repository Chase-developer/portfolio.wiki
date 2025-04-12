This wiki explains the **Markdown chapter viewer** feature of the portfolio website, highlighting its **dynamic loading**, **navigation system**, and **Markdown-to-HTML rendering**. It streamlines content delivery and maintenance, while reducing the number of HTML files and the need for styling rewrites.

This system builds on the concept of [Cloud Storage Optimization](https://github.com/Chase-developer/portfolio/wiki/%E2%98%81%EF%B8%8F-Cloud-Storage-Optimization-via-OCI-SDK-Integration) to keep the experience efficient and maintainable.

---

### 🛠️ Core Purpose

- **Less HTML Maintenance:** Write .txt Markdown files instead of multiple .html pages.
- **Style Inheritance:** All files adopt global styles automatically.
- **Dynamic Navigation:** By just updating a centralized chapter index, the viewer loads everything in sync, with navigation adapting on the fly.
- **Page Reuse:** One HTML page serves all chapters using Thymeleaf and markdown rendering.

---

### 📂 Directory & Routing Flow

Markdown .txt files are stored in an Oracle Cloud bucket under /texts/. Each chapter maps to one file.

Example file:  
/texts/Portfolio Website.txt

The controller dynamically maps the chapter via:

```java
@GetMapping("/journey/{chapter}")
public String journey_chapter(@PathVariable("chapter") String chapter, Model model) {
    if (!JourneyService.isValidChp(chapter)) return "error";
    int chp_i = Integer.valueOf(chapter);
    Chapter chp = JourneyService.getChapter(chp_i);
    if (chp == null) return "error";
    
    model.addAttribute("prev", String.valueOf(chp_i - 1));
    model.addAttribute("next", String.valueOf(chp_i + 1));
    model.addAttribute("showPrev", JourneyService.getChapter(chp_i - 1) != null);
    model.addAttribute("showNext", JourneyService.getChapter(chp_i + 1) != null);
    model.addAttribute("title", chp.getTitle());
    model.addAttribute("file", "/texts/" + chp.getFileLink() + ".txt");
    model.addAttribute("chapters", JourneyService.Chapters);
    
    return "markdowns/chapters";
}
```

Each chapter is defined in a list:

```java
public static final List<Chapter> Chapters = List.of(
    chp(1, "A Career Pivot", "Career Pivot"),
    chp(2, "Learning with Limited Resources", "Limited Resources"),
    ...
);
```

---

### 📝 Markdown Rendering

Instead of hardcoding chapter content, a <textarea> stores the Markdown content, which is dynamically loaded and converted to HTML using **Showdown.js** and **Highlight.js** for code blocks.
```html
<textarea id="raw-text" th:data-src="@{${file}}" hidden></textarea>
<div id="output" class="tab markdown"><span class="loading-text">Loading...<span></div>
```

---

### 🧭 Navigation System

The navigation helps readers follow the journey linearly while also browsing other chapters.

- The **left nav menu** uses a collapsible section labeled `Chapters`, loaded from the same `Chapters` list in the backend.
- **Prev/Next buttons** appear or get disabled automatically based on the current chapter index.
- The current chapter in the nav list is greyed out (can be enhanced with a CSS class).
```html
<a th:href="@{'/journey/' + ${prev}}" th:if="${showPrev}">
    <th:block th:replace="~{fragments/default :: sync-button('Prev')}"/>
</a>
<span th:unless="${showPrev}" class="placeholder">Placeholder</span>
```

---

### 🔄 Dynamic Loading in Action

When a new .txt file and entry are added to Chapters, everything works out of the box:

- The chapter appears in the left navigation.
- Its route is enabled via @GetMapping.
- Its content renders in the same template using Markdown.

This provides extreme flexibility to add/remove/update content without breaking layout or logic.

---

### 🧩 Why This Matters

- 📉 **Reduces static HTML clutter**
- ✏️ **Enables quick edits using plain Markdown**
- 🖼️ **Unified styling with zero per-page CSS**
- 🔁 **Makes adding new content just a matter of 2 lines: one .txt file and one chapter reference**
- 🌐 **Easily scalable to dozens of pages without rewriting logic**
