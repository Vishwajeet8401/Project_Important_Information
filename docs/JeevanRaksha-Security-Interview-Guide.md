# Engineering Documentation & Interview Mastery Guide: JeevanRaksha (District Management System)
## Special Edition: Enterprise-Grade Application Security, Threat Modeling & Cryptographic Architectures

This guide serves as a comprehensive technical reference and interview preparation manual for the **JeevanRaksha / District Management System** codebase, focusing on its security-first architecture. It outlines the core security layers, cryptographic mechanisms (at rest, in transit, and in memory), input sanitization pipelines, threat mitigation filters, and sample answers to technical interview questions.

---

## 1. Security Architecture Overview

JeevanRaksha employs a defense-in-depth model that enforces security checks at every tier of the application lifecycle:

```
[ Client: Angular 18 + FingerprintJS ] 
               |
               | (Secure JWT + X-Device-ID + Sanitized JSON)
               | (DOMPurify client-side sanitization in SafeHtmlPipe)
               v
[ HTTP Firewall & Headers: Spring Security ] -> HSTS, CSP (No unsafe-eval), COOP, CORP, OPTIONS/TRACE blocked
               |
               v
[ Servlet Filter Tier: XssFilter + XssRequestWrapper ] -> Cleans headers, queries, and path parameters
               |
               v
[ JSON Deserialization Tier: StringSanitizationDeserializer ] -> Jackson-layer Jsoup XSS cleaning of JSON request bodies
               |
               v
[ File Upload Protection Layer ] -> Double-extension block, Exif metadata stripping, UUID masking
               |
               v
[ Spring Security Context & JWTFilter ] -> Validates token signatures & matches Fingerprint JS to DeviceSession in DB
               |
               v
[ DTO & Entity Cryptography Layer ] -> Reflection DTO encryption & AttributeEncryptor column-level AES-GCM-256
               |
               v
[ DB Storage ] -> Stores ciphertext (Base64-encoded IV + cipherText)
```

---

## 2. Deep-Dive Security Modules & Code Mechanics

### A. Column-Level Cryptography: Authenticated AES-GCM-256 Encryption at Rest
*   **The Problem:** Storing crime descriptions and reporter details in plain text poses privacy risks. Full database table encryption (TDE) decrypts data automatically during SQL queries, leaving it exposed to database administrators or compromised access logs.
*   **The Solution:** The system uses application-level column encryption via a JPA Attribute Converter ([AttributeEncryptor.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/util/AttributeEncryptor.java)):
    1.  **Encryption Mode:** Uses `AES/GCM/NoPadding` (Galois/Counter Mode), an authenticated encryption algorithm (AEAD). This ensures both data confidentiality and integrity by preventing ciphertext tampering or replay attacks.
    2.  **Unique Initialization Vectors (IV):** Generates a random 96-bit (12-byte) IV for each record using a cryptographically secure random number generator (`SecureRandom`).
    3.  **Key Isolation:** The key is retrieved from the `FIELD_ENCRYPTION_KEY` environment variable.
    4.  **Storage Layout:** Concatenates the IV and ciphertext using a colon separator (`Base64(iv):Base64(ciphertext)`), storing a unique cipher format for identical plain-text values.

```java
@Override
public String convertToDatabaseColumn(String attribute) {
    if (attribute == null) return null;
    try {
        byte[] iv = new byte[12]; // 96-bit IV
        RANDOM.nextBytes(iv);
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.ENCRYPT_MODE, getKey(), new GCMParameterSpec(128, iv));
        byte[] encrypted = cipher.doFinal(attribute.getBytes(StandardCharsets.UTF_8));
        return Base64.getEncoder().encodeToString(iv) + ":" + Base64.getEncoder().encodeToString(encrypted);
    } catch (Exception e) {
        throw new IllegalStateException("Encryption failed", e);
    }
}
```

---

### B. Reflection-Based DTO Encryption Utility
*   **The Problem:** During REST API exchanges, data might need to be encrypted in memory before standard object mapping, or decrypted dynamically based on the DTO type without writing manual mapping logic.
*   **The Solution:** The utility [EncryptDecryptUtil.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/util/EncryptDecryptUtil.java) implements a dynamic Java reflection mapping pattern:
    *   **Field Introspection:** Iterates through declared class variables using reflection: `obj.getClass().getDeclaredFields()`.
    *   **Type Coercion & Cryptography:** Identifies `String` instances, encrypts or decrypts their contents using an AES pipeline, and uses `field.set()` to replace values dynamically in memory. This supports automatic DTO encryption without boilerplate conversions.

---

### C. File Upload Security Pipeline (EXIF Stripping, Double Extensions & Path Traversal)
File uploads are a common attack vector (malicious scripts, path manipulation, or location leaks). The platform enforces a strict file-processing workflow:

1.  **Double Extension & Path Traversal Block ([FileUploadValidationUtil.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/util/FileUploadValidationUtil.java)):**
    *   *Path Traversal Check:* Verifies that filenames do not contain path traversal indicators (`..`, `/`, `\`).
    *   *Double Extension Protection:* Rejects filenames containing more than one dot character (e.g., `payload.pdf.exe`) to prevent executable extensions from masquerading as PDF files:
        ```java
        long dotCount = originalFilename.chars().filter(ch -> ch == '.').count();
        if (dotCount > 1) {
            throw new ValidationException("Double extensions are not allowed");
        }
        ```
    *   *MIME/Extension Verification:* Compares both the file extension and the internal content type header against strict whitelists before generating a safe, unique UUID-based filename.
2.  **GPS & EXIF Metadata Stripping ([MediaStorageServiceImpl.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/serviceImpl/MediaStorageServiceImpl.java#L32-L41)):**
    *   *The Problem:* Citizen-submitted images (e.g., reporting crime locations) contain embedded metadata (EXIF/GPS) that can leak camera types, capture times, and exact coordinates, compromising citizen safety.
    *   *The Solution:* The application processes images through Java's `ImageIO` stream engine:
        ```java
        BufferedImage image = ImageIO.read(file.getInputStream());
        ByteArrayOutputStream os = new ByteArrayOutputStream();
        ImageIO.write(image, "jpg", os);
        ```
        By reading the raw pixel array and writing it back to a byte array, the server drops EXIF headers and metadata blocks, ensuring anonymous submissions.

---

### D. Dual-Layer HTML Sanitization (DOMPurify + JSoup)
To mitigate Cross-Site Scripting (XSS) at both rest and runtime, the platform uses a dual-layer sanitization pipeline:

1.  **Server-Side JSON Sanitization ([StringSanitizationDeserializer.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/config/StringSanitizationDeserializer.java)):**
    Intercerpts JSON payloads during Jackson parsing using `@JsonComponent`. Standard fields are processed via `Jsoup.clean(value, Safelist.none())` to strip all HTML tags, while rich text fields use a whitelisted safe schema (`Safelist.relaxed()`).
2.  **Server-Side Parameter Sanitization ([XssRequestWrapper.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/security/XssRequestWrapper.java)):**
    A servlet filter interceptor sanitizes query parameters, request headers, and path variables using `XssFilter`.
3.  **Client-Side DOMPurify Pipe ([safe-html.pipe.ts](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtManagementProjectUi/districtmanagement_ui/src/app/pipes/safe-html.pipe.ts)):**
    For dynamic data rendered in the browser, the Angular application applies a custom `safeHtml` pipe:
    ```typescript
    transform(value: string | null | undefined): SafeHtml {
      if (!value) return '';
      const sanitizedContent = DOMPurify.sanitize(value);
      return this.sanitizer.bypassSecurityTrustHtml(sanitizedContent);
    }
    ```
    This ensures that even if a database compromise injects a script tag into a text field, DOMPurify strips it client-side before Angular renders the HTML.

---

### E. Frontend Route Protection, Structural Directives & Device Session Binding
The Angular client coordinates security state validation and dynamic DOM access controls:
*   **Structural Role Directives ([has-role.directive.ts](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtManagementProjectUi/districtmanagement_ui/src/app/core/directives/has-role.directive.ts)):** The template directive `*appHasRole="['ROLE_ADMIN']"` handles client-side access control. It dynamically instantiates or clears DOM views (`ViewContainerRef`) using roles verified by the auth service.
*   **Multi-Guard Route Protection ([auth.guard.ts](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtManagementProjectUi/districtmanagement_ui/src/app/core/auth/auth.guard.ts)):** Employs three route guards:
    1.  `authGuard`: Requires a valid token before displaying dashboard components.
    2.  `roleGuard`: Matches token roles against standard path parameters (`data.roles`).
    3.  `guestGuard`: Redirects authenticated users away from public pages (e.g., login) back to the operational dashboard.
*   **Device Fingerprinting ([auth.service.ts](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtManagementProjectUi/districtmanagement_ui/src/app/core/auth/auth.service.ts)):** During app initialization, the client generates a hardware fingerprint using FingerprintJS (`visitorId`), storing it in a secure cookie: `SameSite=Lax; Secure`. This fingerprint is attached as an `X-Device-ID` header on all API calls, which the server validates against the user's active session in the database.

---

### F. Spring Security Hardening & Argon2id Hashing
The backend configuration ([SecurityConfig.java](file:///C:/Users/Vishwajeet%20Kalokhe/Desktop/DistrictManagmet/districtmanagement_svc/src/main/java/com/infinitio/districtmanagementsvc/config/SecurityConfig.java)) includes:
*   **Argon2id Hashing:** Uses `Argon2PasswordEncoder(16, 32, 1, 65536, 3)` (salt 16B, hash 32B, parallelism 1, memory 64MB, iterations 3) to protect password hashes from GPU-based brute-force attacks.
*   **Strict Security Headers:** Configures browser policies:
    *   *CSP:* Restricts script sources, disabling `'unsafe-eval'`.
    *   *HSTS:* Enforces HTTPS redirects (`max-age=31536000`, includeSubdomains, preload).
    *   *Permissions Policy:* Blocks browser features: `camera=(), microphone=(), geolocation=(self)`.
    *   *COOP & CORP:* Adds Cross-Origin-Opener and Resource Policies to isolate context.
*   **HTTP Method Restrictions:** Blocks `TRACE` and `OPTIONS` requests.

---

## 3. Step-by-Step Project Explanation (STAR Method Script)

### Situation & Task (S & T)
> "In my recent project, I developed **JeevanRaksha**, a public safety and case management platform designed for district administrations. The system allows citizens to submit anonymous safety tips while providing department users and NGOs with an audited tracking dashboard. 
> 
> The core challenge was to design a secure platform that could handle sensitive data. I was responsible for securing citizen data against internal leaks, preventing session hijacking, and sanitizing user inputs to mitigate XSS vulnerabilities."

### Action (A)
> "To execute this, I designed a multi-layer security system using **Spring Boot 3.5** and **Angular 18**. 
> 
> On the backend, I implemented AES-256 GCM encryption using JPA Attribute Converters to protect PII fields at rest. I also set up a Reflection utility to automatically encrypt and decrypt DTO string properties in memory. To secure file uploads, I wrote a file validation pipeline that strips EXIF metadata from images to prevent location leaks, blocks double extensions, and restricts file formats. 
> 
> To mitigate XSS, I built a sanitization pipeline using a custom Jackson deserializer and an anti-XSS servlet filter wrapper, both using JSoup to sanitize inputs before they reached controller mappings. On the client, I implemented dynamic route guards, a structural role directive (`appHasRole`), and a custom Angular pipe using DOMPurify for client-side HTML sanitization. Finally, I bound active JWT sessions to hardware fingerprints using FingerprintJS and configured Spring Security to use Argon2id for password hashing."

### Result (R)
> "These security implementations protected user data across the platform. By encrypting sensitive fields, we secured citizen identities from direct database access. The dynamic input sanitization pipeline blocked XSS injection attempts globally. Additionally, the device session binding and Argon2id password hashing protected the admin dashboard against credential cracking and session hijacking."

---

## 4. Direct Technical Interview Questions & Answers

### Q1: Why did you choose GCM mode (AES/GCM/NoPadding) instead of CBC mode for column-level encryption?
**Model Answer:**
> "AES in Cipher Block Chaining (CBC) mode only provides data confidentiality. It does not verify data integrity, which makes it vulnerable to bit-flipping and padding oracle attacks if an attacker can modify the stored database values.
> 
> In contrast, Galois/Counter Mode (GCM) is an Authenticated Encryption with Associated Data (AEAD) mode. It encrypts the data and generates an authentication tag (128-bit). During decryption, the algorithm verifies this tag to ensure the ciphertext has not been tampered with. This protects the data from unauthorized updates and ensures both confidentiality and integrity at the column level."

### Q2: Explain the security benefits of using a custom Jackson deserializer for HTML sanitization instead of doing it in the database repository layer.
**Model Answer:**
> "Performing sanitization during Jackson deserialization (via `@JsonComponent`) creates a secure gateway at the entry point of our Spring application. 
> 
> If sanitization is deferred to the database repository or mapper layers, the unsanitized payload remains raw within controller models and business logic. An attacker could exploit this by triggering XSS execution in downstream integrations (like logs, notifications, or validation exception emails). Cleaning the payload during deserialization ensures that string values are safe before they reach our business logic or validation frameworks."

### Q3: How does your file upload workflow mitigate path traversal, double-extension, and location tracking vulnerabilities?
**Model Answer:**
> "We secure file uploads using three validation checks in `FileUploadValidationUtil` and `MediaStorageServiceImpl`:
> 
> 1.  **Path Traversal Check:** We inspect the filename string, rejecting requests that contain path indicators (`..`, `/`, `\`) to prevent directory traversal attacks.
> 2.  **Double-Extension Block:** We reject filenames containing more than one dot character (e.g., `payload.pdf.exe`) to prevent executable files from masquerading as safe attachments.
> 3.  **GPS & EXIF Metadata Stripping:** We read uploaded images using `ImageIO.read` and write them to a new output stream using `ImageIO.write`. This processes the raw pixel data and drops metadata headers, ensuring citizen location coordinates are not stored."

---

## 5. Production Scenario & Troubleshooting Questions

### Scenario 1: Managing Key Rotation for Column-Level Encryption
**Question:** *"How would you perform an encryption key rotation for the `FIELD_ENCRYPTION_KEY` in production without causing data access outages for existing records?"*
**Model Answer:**
> "Rotating encryption keys in production requires supporting both old and new keys to prevent outages:
> 
> 1.  **Dual-Key Configuration:** We update the backend configuration to support two keys: the primary key (used for encrypting new writes and updates) and a list of fallback keys (used to decrypt historical data).
> 2.  **Decryption Fallback Logic:** We modify the `convertToEntityAttribute` method to try decrypting records using the primary key first. If decryption fails, the method attempts to decrypt the data using the fallback keys:
>     ```java
>     try {
>         return decrypt(dbData, primaryKey);
>     } catch (Exception e) {
>         return decrypt(dbData, oldFallbackKey);
>     }
>     ```
> 3.  **Asynchronous Migration:** We run a background migration script that reads encrypted rows, decrypts them using the old key, encrypts them using the new primary key, and updates the database.
> 4.  **Cleanup:** Once all records are updated, we remove the fallback key configuration from the environment variables."

### Scenario 2: Handling Legitimate Browser Changes and Device Lockouts
**Question:** *"Because you bind JWT sessions to browser fingerprints, an admin who updates their browser may trigger a device mismatch lockout. How does the system handle this without compromising security?"*
**Model Answer:**
> "To prevent false positives from locking out users during browser updates, the system uses step-up authentication:
> 
> 1.  **Mismatch Detection:** When the JWT filter detects a fingerprint mismatch, it blocks the request and returns a `DEVICE_MISMATCH` error code.
> 2.  **Re-Authentication Challenge:** Instead of a permanent lockout, the Angular client directs the user to a step-up challenge page.
> 3.  **OTP Verification:** The user must enter a one-time password (OTP) sent to their registered mobile number or email.
> 4.  **Session Update:** Once verified, the backend updates the active `DeviceSession` record with the new browser fingerprint, allowing the user to resume their session securely."
