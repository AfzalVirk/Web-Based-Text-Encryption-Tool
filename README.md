# 🔐 Web-Based Text Encryption Tool

## 📘 Project Overview
This project is a **single-page web application** that allows users to **encrypt, decrypt, and hash text** using various encryption algorithms.  
It demonstrates how encryption ensures **data confidentiality** and **security** in real-world applications.

---

## 🚀 Features
- Encrypt and decrypt text instantly.
- Multiple algorithms supported:
  - Caesar Cipher
  - Base64
  - AES (Advanced Encryption Standard)
  - DES (Data Encryption Standard)
  - SHA-256 (Hashing)
- Copy ciphertext easily.
- Real-time validation for missing inputs or keys.
- Dark hacker-themed UI (HTML, CSS, JS).
- Fully functional Flask backend (Python).

---

## 🧠 Technologies Used
| Component | Technology / Library |
|------------|----------------------|
| **Frontend** | HTML, CSS, JavaScript |
| **Backend** | Python (Flask) |
| **Encryption Libraries** | PyCryptodome, hashlib, base64 |
| **Environment** | Google Colab |
| **Additional Tool** | Flask-CORS |

---

## ⚙️ How It Works
1. User enters plaintext in the text area.  
2. Selects an encryption algorithm and (optionally) provides a key.  
3. Clicks **Encrypt**, **Decrypt**, or **Hash**.  
4. The frontend sends the data to Flask backend via a POST request.  
5. The backend processes and returns the encrypted/decrypted/hash output.  
6. The output is displayed instantly on the webpage.

---

## 🧩 API Endpoints
| Endpoint | Method | Description |
|-----------|--------|-------------|
| `/encrypt` | POST | Encrypts plaintext using selected algorithm |
| `/decrypt` | POST | Decrypts ciphertext using selected algorithm |
| `/hash` | POST | Hashes input text using SHA-256 |
| `/health` | GET | Checks backend health status |

---

## 🧪 Example Algorithms

### Caesar Cipher
Shift each letter by a key value.  
Example:  
`HELLO` → (key=3) → `KHOOR`

### AES Encryption
Uses **AES-256-CBC** mode with proper key derivation, IV, and padding.  
Highly secure for symmetric encryption.

### DES Encryption
Older encryption standard using 56-bit keys — included for educational purposes.

### SHA-256 Hashing
One-way hashing for password or integrity protection.

---

## 🧰 Validation
- Prevents empty input.  
- Requires key for Caesar, AES, and DES.  
- Disables decryption for hashes.  
- Displays clear error messages.

---

## 🧾 Example Test Results

| Algorithm | Input | Key | Output (Sample) |
|------------|--------|-----|----------------|
| Caesar Cipher | `HELLO` | `3` | `KHOOR` |
| Base64 | `hello123` | — | `aGVsbG8xMjM=` |
| AES | `mysecret` | `1234` | Encrypted text |
| DES | `data` | `key123` | Encrypted text |
| SHA-256 | `password` | — | `5e884898da...` |

---

## 🧩 Folder Structure
```
├── app.py                # Main Flask backend
├── README.md             # Project documentation
├── templates/            # (Optional) Frontend HTML if separated
└── static/               # (Optional) CSS / JS files
```

---

## 📸 Screenshots
*(Add screenshots of your tool here if available)*

---

## 🔗 Links
- **GitHub Repository:** [Paste your repo link here]
- **Demo Video:** [Paste your demo video link here]

---

## 🏁 Conclusion
This project successfully demonstrates the **core principles of encryption, decryption, and hashing** through an interactive web interface.  
It highlights how security mechanisms like **AES** and **SHA-256** ensure data privacy and protection.  
Perfect for students and beginners exploring **Information Security**.

---
