# Peer2Loan – Month-on-Month Pooled Lending Platform (Team 22)

**Peer2Loan** is a digital chit-fund-style application that enables small community groups to pool fixed monthly amounts where one member receives the entire pot in a rotating cycle — without dividends or auctions.  
The platform ensures **transparency, auditability, and security** through a MERN-based solution.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Personas & User Journey](#personas--user-journey)
- [Technology Stack](#technology-stack)
- [Setup & Hosting Instructions](#setup--hosting-instructions)
- [Team Contributions](#team-contributions)
- [References](#references)
- [Links](#links)

---

## Problem Statement
Community savings groups often struggle to manage pooled lending cycles transparently.  
There’s usually no reliable, auditable mechanism to:
- Track monthly contributions.
- Enforce turn order or payouts.
- Manage late payments or defaults.

---

## Solution Overview
**Peer2Loan** provides a secure digital ledger that:
- Predetermines or randomizes turn order.
- Logs every transaction for transparency.
- Separates user roles (Admin, Member, Auditor) for accountability.
- Enables end-to-end management of pooled lending cycles.

The platform is built using the **MERN Stack**, combining robust backend logic with a responsive frontend.

*Figure 1 (in report): System architecture diagram showing React frontend, Express backend, and MongoDB database connected via REST APIs.*

---

## Personas & User Journey

### 1. Admin
- Creates and manages lending groups.
- Defines pool parameters and member list.
- Approves/rejects payment proofs and executes payouts.

### 2. Member
- Accepts invitations and uploads payment proofs.
- Views timeline for their turn and status updates.
- Tracks contributions (Pending / Paid / Late).

### 3. Auditor
- Monitors all transactions.
- Has **read-only** access for verification.
- Ensures full transparency of the system.

---

## Technology Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React 18, TypeScript, Vite, Radix UI, shadcn/ui |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |
| **Authentication & Security** | JWT, bcrypt |
| **Middleware** | Express.js Access Control (`verifyToken`, `isGroupAdmin`) |

---

## Setup & Hosting Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Srinjoy003/Peer2Loan.git
   cd Peer2Loan
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   # Create a .env file and configure MongoDB URI and JWT_SECRET
   npm start
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. **Access Application**
   ```
   http://localhost:5173
   ```

---

## Team Contributions

| Member | Role | Contributions |
|---------|------|----------------|
| **Srinjoy Sengupta** | Tech Lead | System architecture, backend + frontend integration |
| **Souradeep Das** | Developer | Cycle logic, payment APIs, dashboards |
| **Kushal Mukherjee** | Developer | Cycle logic, payment APIs, dashboards |
| **Keshav Dubey** | UI/UX | Frontend design using Radix UI and shadcn/ui |
| **Rahul Chand** | Developer | MongoDB schema design and QA testing |

---

## References
1. [React Documentation](https://react.dev/)
2. [Node.js](https://nodejs.org/en/docs/)
3. [Express.js](https://expressjs.com/)
4. [MongoDB](https://www.mongodb.com/docs/)
5. [Vite](https://vitejs.dev/)
6. [Radix UI](https://www.radix-ui.com/)
7. [shadcn/ui](https://ui.shadcn.com/)
8. [JWT](https://jwt.io/introduction)

---

## Links
- **Demo Video:** [YouTube](https://youtu.be/QKmbcKAk2vA?si=5jQeDT1iIxuUUKZ_)
- **Presentation:** [Google Slides](https://docs.google.com/presentation)
- **Figma Flow:** [View Design](https://www.figma.com/design/em0ujcIstNjmo42WojxA6C/Peer2Loan?node-id=9-5891&t=ai4Hp2fsCieTNJwi-1)

---

## Date
**December 2, 2025**
