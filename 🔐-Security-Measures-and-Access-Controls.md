Security and access control were implemented in multiple layers to balance safety with performance. These measures prevent unauthorized access, reduce injection risks, and ensure content integrity across the website.

---

### 🧱 Referrer-Based Filter (Soft Block)

A lightweight **referrer check filter** was implemented to block general users from directly accessing static files like CSS, JS, and custom views. While easily bypassable by advanced users, this adds a **layer of obscurity** for casual browsers.

```java
private static final String ALLOWED_REFERER = PortfolioUtils.isInProject() ? "http://localhost" : "https://chase-developer.com";

private static final Map<String, AntPathRequestMatcher> Matchers;
static {
	Map<String, AntPathRequestMatcher> map = new HashMap<>();
	map.put("css", new AntPathRequestMatcher("/css/**"));
	map.put("js", new AntPathRequestMatcher("/js/**"));
	map.put("images", new AntPathRequestMatcher("/images/**"));
	map.put("fonts", new AntPathRequestMatcher("/fonts/**"));
	map.put("videos", new AntPathRequestMatcher("/videos/**"));
	map.put("texts", new AntPathRequestMatcher("/texts/**"));
	map.put("views", new AntPathRequestMatcher("/views/**"));
	Matchers = Collections.unmodifiableMap(map);
}

@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {
	String requestPath = request.getRequestURI();
	String[] segment = requestPath.split("/");
	if (segment.length <= 1) {
		filterChain.doFilter(request, response);
		return;
	}
	String firstPathSegment = segment[1];
	AntPathRequestMatcher matcher = Matchers.get(firstPathSegment);
	if (matcher != null && matcher.matches(request)) {
		String referer = request.getHeader("Referer");
		if (referer == null || !referer.startsWith(ALLOWED_REFERER)) {
			response.sendError(HttpServletResponse.SC_FORBIDDEN, "Forbidden");
			return;
		}
	}
	filterChain.doFilter(request, response);
}
```

---

### 🧰 Spring Security Configuration

A strict **Content Security Policy (CSP)** is enforced via Spring Security to prevent XSS and injection attacks. The app also uses **URL path whitelisting** to avoid exposing sensitive endpoints.

```java
public static final String[] StaticCalls = new String[] {
	"/css/**", "/js/**", "/images/**", "/fonts/**", "/texts/**", "/videos/**"
};

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
	http.headers((headers) ->
		headers.contentSecurityPolicy((csp) ->
			csp.policyDirectives("default-src 'self' https://objectstorage.eu-frankfurt-1.oraclecloud.com https://cdnjs.cloudflare.com;"))
	);
	http.csrf((csrf) -> csrf.disable()); // Safe to disable for static GET-based websites
	http.authorizeHttpRequests((authorize) ->
		authorize
			.requestMatchers(HttpMethod.GET, "/", "/error", "/htb/**", "/home/**", "/favicon.ico", "/journey/**", "/views/**").permitAll()
			.requestMatchers(HttpMethod.GET, StaticCalls).permitAll()
			.anyRequest().authenticated()
	);
	return http.build();
}
```

---

### 🚫 Git Ignore: Development Safety

Sensitive development-only files like `.env` are protected from version control exposure using `.gitignore`. Only the **compute instance** and **developer local machine** have access.

.gitignore
```
.env
```

---

### Pre-Authorized Bucket Access and LFI Mitigation

The Oracle Bucket is integrated in a **pre-authorized URL** setup. A hash map controls access and ensures that files served come only from known, safe paths.

All input paths undergo **validation against traversal attacks** using `isValidPath`.

```java
@GetMapping("/images/**")
public ResponseEntity<byte[]> getPngFile(HttpServletRequest request) throws IOException {
	String filePath = request.getRequestURI().replaceFirst("/images/", "");

	if (!isValidPath("images", "png", filePath))
		return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();

	String url = storage_service.getPreAuthURL("images/" + filePath);
	if (url == null)
		return ResponseEntity.status(HttpStatus.NOT_FOUND).build();

	return ResponseEntity.status(HttpStatus.FOUND)
			.header(HttpHeaders.LOCATION, url)
			.build();
}
```

Validation method:

```java
private static boolean isValidPath(String directory, @Nullable String fileExtension, String filePath) throws IOException {
	String regex = fileExtension == null ? "^[a-zA-Z0-9/_\\.\\-]+$" : "^[a-zA-Z0-9/_\\.\\-]+\\." + fileExtension + "$";
	if (!filePath.matches(regex))
		return false;

	String staticPath = "static/" + directory;
	Path basePath = Paths.get(staticPath).toAbsolutePath().normalize();
	Path requestedPath = basePath.resolve(filePath).normalize();

	if (fileExtension != null && !filePath.endsWith("." + fileExtension))
		return false;

	if (!requestedPath.startsWith(basePath))
		return false;

	return true;
}
```

---

### ✅ Summary of Benefits

- ❌ Blocks casual access to static files via referrer
- 🛡️ Uses CSP headers to mitigate injections
- 🔒 Prevents LFI and path traversal via strict input validation
- 🚫 Ensures private files are never committed
- 🎯 Only whitelisted resources are available to the public

These layered approaches provide both a secure foundation and future flexibility as new features are introduced.
