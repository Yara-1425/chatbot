
# 🎙️ Voice Assistant Chatbot (Gemini AI)

A responsive, Arabic-supported voice chatbot web application powered by **Google Gemini API**. It enables users to interact naturally using real-time speech recognition (Speech-to-Text) and audio responses (Text-to-Speech), backed by a secure PHP backend.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript 
* **Backend:** PHP 
* **APIs Used:** 
  * Google Gemini API (`gemini-2.5-flash`)
  * Web Speech API (`SpeechRecognition` & `SpeechSynthesis`)

---

## 📂 Project Structure

```
├── index.html         # Main interface structure
├── style.css          # Dark UI styling & chat components
├── app.js             # Voice input/output logic & backend communication
├── config.php         # Holds the secure GEMINI_API_KEY (git-ignored)
├── .htaccess          # Security rules & server routing permissions
└── api/
    └── chat.php       # PHP backend script connecting to Gemini API

```

---

##  Deployment Notes & Server Fixes (.htaccess)

To resolve HTTP routing and permission issues the following configurations were applied:

1. **Separation of Concerns:** Kept `chat.php` inside an `api/`
2. **Access Control Rules (`.htaccess`):** Configured strict rules to allow direct `POST` requests to `chat.php` while blocking public web access to sensitive configuration files:

```
# Allow direct POST access to the chat endpoint
<Files "chat.php">
    Order Allow,Deny
    Allow from all
</Files>

# Protect sensitive API credentials from direct public access
<Files "config.php">
    Order Allow,Deny
    Deny from all
</Files>

```

3. Put your secret Gemini API key strictly inside the protected config.php file on the server.

```
  define('GEMINI_API_KEY', 'PUT IT HERE');

``` 
---
<img width="671" height="871" alt="image" src="https://github.com/user-attachments/assets/f91b0e2d-dbc9-4ade-9baf-3430292d1823" />


---

```

```
