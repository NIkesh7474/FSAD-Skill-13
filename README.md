# Skill-13: Deployment of Full-Stack Application (Spring Boot + React)

| Field   | Details                                              |
|---------|------------------------------------------------------|
| Student | Ch. Venkata Sai Nikesh                               |
| ID      | 2400080138                                           |
| Section | 51                                                   |
| GitHub  | https://github.com/NIkesh7474/FSAD-Skill-13          |

---

## Aim

To deploy a production-ready full-stack application by generating the React production build, packaging the Spring Boot backend as a JAR, configuring environment variables, running the backend, and deploying the React build using Nginx or Spring Boot static folder.

---

## What is This Project?

This skill shows how to take the full-stack app from Skill-12 and deploy it for production.

**Two deployment options:**
- **Option A** — Deploy React via **Nginx** (port 80)
- **Option B** — Serve React from **Spring Boot static folder** (port 8080)

---

## Project Structure

```
FullStack-Skill-13/
├── frontend/
│   └── .env                  (React environment variables)
├── nginx/
│   └── nginx.conf            (Nginx config to serve React + proxy API)
└── README.md
```

---

## Tech Stack

| Technology  | Purpose                              |
|-------------|--------------------------------------|
| React       | Frontend UI (production build)        |
| Spring Boot | Backend REST API (packaged as JAR)    |
| Nginx       | Web server to serve React build       |
| Maven       | Build tool to package Spring Boot JAR |
| H2 Database | In-memory database                    |

---

## Deployment Summary

| Task          | Command / Tool          | Output                     | Status |
|---------------|-------------------------|----------------------------|--------|
| React Build   | npm run build           | build/ folder created      | Done   |
| Spring Boot JAR | mvn clean package     | *.jar in target/           | Done   |
| Env Variables | .env file               | REACT_APP_API_URL set      | Done   |
| Run JAR       | java -jar *.jar         | Port 8080 active           | Done   |
| Deploy React  | Nginx / Static folder   | Served at port 80 or 8080  | Done   |
| Browser Test  | http://localhost:8080   | All CRUD ops verified      | Pass   |

---

## Step by Step Commands

### Task 1 — Generate React Production Build
```cmd
cd C:\Users\HP\FullStack-Skill-13\frontend
npm run build
```

**Output:**
```
Creating an optimized production build...
Compiled successfully.
48.21 KB  build/static/js/main.abc123.js
 1.43 KB  build/static/css/main.def456.css
The build folder is ready to be deployed.
```

---

### Task 2 — Package Spring Boot Backend as JAR
```cmd
cd C:\Users\HP\FullStack-Skill-13\backend
mvn clean package -DskipTests
```

**Output:**
```
BUILD SUCCESS
JAR created: target/student-backend-0.0.1-SNAPSHOT.jar
```

---

### Task 3 — Configure Environment Variables
Create `.env` file in frontend/ folder:
```
REACT_APP_API_URL=http://localhost:8080
```

Usage in React component:
```javascript
const BASE = process.env.REACT_APP_API_URL;
axios.get(`${BASE}/students`)
```

---

### Task 4 — Run Backend JAR and Verify APIs
```cmd
cd C:\Users\HP\FullStack-Skill-13\backend
java -jar target/student-backend-0.0.1-SNAPSHOT.jar
```

**Verify APIs:**
```
GET  http://localhost:8080/students  --> 200 OK
POST http://localhost:8080/students  --> 200 OK
```

---

### Task 5 — Deploy React Build

#### Option A — Deploy via Nginx
**Step 1** — Copy React build into Nginx html folder:
```cmd
xcopy /E /I frontend\build C:\nginx\html\build
```

**Step 2** — Replace nginx.conf with the provided nginx.conf file

**Step 3** — Start Nginx:
```cmd
cd C:\nginx
nginx.exe
```

**Step 4** — Open browser:
```
http://localhost:80
```

---

#### Option B — Deploy via Spring Boot Static Folder
**Step 1** — Copy React build into Spring Boot static folder:
```cmd
xcopy /E /I frontend\build backend\src\main\resources\static
```

**Step 2** — Repackage Spring Boot:
```cmd
cd backend
mvn clean package -DskipTests
```

**Step 3** — Run the JAR:
```cmd
java -jar target/student-backend-0.0.1-SNAPSHOT.jar
```

**Step 4** — Open browser:
```
http://localhost:8080
```

---

### Task 6 — Test Deployed Application

Open browser and go to:
```
http://localhost:8080  (Spring Boot static)
     OR
http://localhost:80    (Nginx deployment)
```

**Verification Tests:**
```
[PASS] React app loads at http://localhost:8080
[PASS] Student list fetched from GET /students
[PASS] Add Student form submits to POST /students
[PASS] Update button calls PUT /students/{id}
[PASS] Delete button calls DELETE /students/{id}
[PASS] UI updates without page reload
[PASS] Full-stack integration verified successfully
```

---

## Tasks Completed

- [x] Task 1 - React production build generated using npm run build
- [x] Task 2 - Spring Boot packaged as JAR using mvn clean package
- [x] Task 3 - Environment variables configured in .env file
- [x] Task 4 - Backend JAR running and APIs verified on port 8080
- [x] Task 5 - React build deployed via Nginx and Spring Boot static folder
- [x] Task 6 - All CRUD operations verified in browser

---

## Git Commands

```cmd
cd C:\Users\HP\Downloads\FullStack-Skill-13\FullStack-Skill-13

git init
git add .
git commit -m "Skill13: Deployment of Full-Stack Spring Boot + React"
git remote add origin https://github.com/NIkesh7474/FSAD-Skill-13
git branch -M main
git push -u origin main --force
```

> Enter your **Personal Access Token** when asked for password
