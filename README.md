# 🌿 **📦 Lush Task 2 – API Tests (Full GitHub Repo)**

```
lush-task-2-api-tests/
│
├── collections/
│   └── Lush Task 2 – API Tests.postman_collection.json
│
├── environments/
│   └── lush-env.postman_environment.json
│
├── .gitignore
│
└── README.md
```

---

# 📄 **README.md **

```
# 🌿 Lush Task 2 – API Test Collection

This repository contains the Postman API tests created for **Lush QA Task 2**.  
The collection includes both **manual** and **automation-style** tests covering:

- Product endpoints (`GET`, `POST`, `PUT`, `DELETE`)
- Authentication flows (`POST /login`)
- Positive and negative test scenarios
- Dynamic variable handling using Postman scripts

---

## 📁 Repository Structure

```
collections/
    Lush Task 2 – API Tests.postman_collection.json
environments/
    lush-env.postman_environment.json
```

---

## 🚀 Importing the Tests into Postman

1. Open Postman  
2. Click **Import**  
3. Upload the collection JSON  
4. Upload the environment JSON (optional)  
5. Select the environment before running tests

---

## 🧪 Running Tests via Newman (optional)

### Install Newman
```
npm install -g newman
```

### Run the collection
```
newman run "collections/Lush Task 2 – API Tests.postman_collection.json"
```

### Run with environment
```
newman run "collections/Lush Task 2 – API Tests.postman_collection.json" \
  -e "environments/lush-env.postman_environment.json"
```

---

## ⚙️ GitHub Actions CI (optional)

To automatically run your Postman tests on every push, create:

`.github/workflows/newman.yml`

```
name: Run Postman Tests

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  newman:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Install Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install Newman
        run: npm install -g newman

      - name: Run Postman Collection
        run: |
          newman run "collections/Lush Task 2 – API Tests.postman_collection.json" \
            -e "environments/lush-env.postman_environment.json"
```

---

## 📝 Notes

- This the first time that I have ever done this espically for Postman so I am intrested to see if this works

---

## 👤 Author

Created by **Gerard Howard** for Lush QA Task 2.
```

---

# 🗂️ **.gitignore **

```
# Node / Newman
node_modules/
npm-debug.log

# macOS
.DS_Store

# Postman temp files
*.postman_dump
```
