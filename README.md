# 🏥 Hospital Management System with RBAC + AI Chatbot

A production-ready **Hospital Management System (HMS)** built with secure **Role-Based Access Control (RBAC)** and an integrated **AI-powered chatbot**.
Designed for scalability, security, and real-world hospital workflows.

---

## 🚀 Features

### 🔐 Role-Based Access Control (RBAC)

Supports 4 distinct user roles:

| Role         | Access Level                               |
| ------------ | ------------------------------------------ |
| 🧑‍⚕️ Doctor | Clinical records, prescriptions, diagnosis |
| 👩‍⚕️ Nurse  | Patient vitals, care tracking              |
| 🧑‍💼 Admin  | User management, billing, analytics        |
| 🧑 Patient   | Self-service portal                        |

---

### 🤖 Integrated AI Chatbot

* Appointment booking
* FAQs & hospital info
* Billing queries
* Prescription clarification
* Smart escalation to human staff
* Role-aware responses

---

## 🏗 System Architecture

```
Frontend (Web/Mobile)
        ↓
API Gateway
        ↓
Backend Services
(Auth + HMS Core + Chatbot)
        ↓
PostgreSQL + Redis
        ↓
Cloud Storage / External APIs
```

---

## 🧰 Tech Stack

### Frontend

* React / Next.js (Web)
* Flutter (Mobile Ready)

### Backend

* Node.js (Express) / Django
* RESTful APIs

### Database

* PostgreSQL (Primary DB)
* Redis (Caching & sessions)

### AI / Chatbot

* LLM API or RAG-based chatbot
* Intent detection + fallback escalation

### Deployment

* AWS / Azure / GCP
* Docker-ready

---

## 🔐 Authentication & Security

* JWT Authentication (Access + Refresh Tokens)
* Role-based routing
* Password hashing (bcrypt)
* HTTPS enforced
* MFA for Admin & Doctor
* Audit logging
* SQL Injection & XSS protection

---

## 📦 Core Modules

### 🧑 Patient Module

* Book appointments
* View prescriptions
* Download medical reports
* Pay bills
* Chatbot support

---

### 🧑‍⚕️ Doctor Module

* Patient medical history
* Create diagnosis & prescriptions
* Manage schedule
* Internal messaging

---

### 👩‍⚕️ Nurse Module

* Update vitals
* Medication tracking
* Assigned patient dashboard
* Shift checklist

---

### 🧑‍💼 Admin Module

* User & role management
* Billing system
* Hospital analytics
* Audit logs
* Appointment oversight

---

## 🤖 Chatbot Capabilities

| Feature             | Description                    |
| ------------------- | ------------------------------ |
| Appointment Booking | Conversational scheduling      |
| FAQs                | Timings, departments, services |
| Billing Support     | Payment & invoice queries      |
| Clinical Assistance | Drug info (staff only)         |
| Escalation          | Human handoff support          |

---

## 🗄 Database Design

### Key Tables

* users
* roles
* permissions
* patients
* doctors
* appointments
* medical_records
* prescriptions
* billing

---

## 🔗 API Endpoints (Sample)

```
POST   /auth/login
POST   /auth/register
GET    /patients/:id
POST   /appointments
GET    /doctor/schedule
POST   /chatbot/message
```

---

## 📊 RBAC Permission Matrix

| Feature       | Admin | Doctor | Nurse   | Patient  |
| ------------- | ----- | ------ | ------- | -------- |
| View Records  | ✅     | ✅      | ✅       | Own Only |
| Edit Records  | ❌     | ✅      | Limited | ❌        |
| Prescriptions | ❌     | ✅      | ❌       | View     |
| Billing       | ✅     | View   | ❌       | Own      |
| Staff Mgmt    | ✅     | ❌      | ❌       | ❌        |

---

## ⚡ Scalability

* Microservices-ready architecture
* Horizontal scaling support
* Redis caching
* DB indexing
* Load balancer ready
* Read replicas support

---

## 🛡 Compliance Ready

* Audit logs
* Patient access tracking
* Encrypted storage
* Backup & recovery strategy
* HIPAA-ready architecture (configurable)

---

## 📁 Project Structure

```
/frontend
/backend
  /auth
  /modules
    /patients
    /appointments
    /billing
  /chatbot
/database
/docs
```

---

## 🧪 Future Enhancements

* Telemedicine integration
* Voice-enabled chatbot
* Wearable device integration
* AI diagnosis assistance
* Multi-hospital support
* Offline-first mobile app

---

## 🛠 Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/hospital-management-system.git
cd hospital-management-system
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Setup Environment Variables

Create `.env` file:

```
DB_URL=
JWT_SECRET=
REDIS_URL=
OPENAI_API_KEY=
```

---

### 4️⃣ Run the Project

```bash
npm run dev
```

---

## 🤝 Contributing

Contributions are welcome!
Feel free to open issues or submit pull requests.

---

## 📜 License

MIT License — Free to use and modify.

---

## 👨‍💻 Author

**Your Name**
AI + Full Stack Developer
Building real-world scalable systems 🚀

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!
