# maintenance-management-system

# Maintenance and Service Request System

A Progressive Web Application (PWA) built for **Rizal College of Taal** to digitize and streamline maintenance operations for equipment and facilities.

> 🎓 Undergraduate Thesis — Bachelor of Science in Computer Science, 2025

---

## 📋 Overview

This system replaces manual paper-based and spreadsheet maintenance processes with an integrated digital platform. It supports multiple user roles and works both online through PWA caching.

---

## ✨ Features

- 📝 **Work Order Management** — Create, track, and close maintenance work orders
- 📦 **Inventory Management** — Monitor parts and supplies
- 👷 **Technician Management** — Assign tasks and track technician performance
- 📊 **Analytics Dashboard** — MTTR, completion rates, and productivity metrics
- 🔔 **Real-time Notifications** — WebSocket alerts for new orders and deadlines
- 🔒 **Role-based Access Control** — Admin, Supervisor, Technician, and Requester roles

---

## 🛠️ Tech Stack

| Layer | Technology |
| Frontend | Angular, TypeScript |
| Backend | Spring Boot, Java |
| Database | PostgreSQL |
| Auth | JWT, BCrypt, CSRF Protection |
| Real-time | WebSocket |
| Architecture | Progressive Web App (PWA) |

---

## 👥 User Roles

- **Admin** — Full system control, user management, analytics
- **Maintenance Supervisor** — Oversee work orders and technicians
- **Technician** — View and update assigned tasks
- **Requester / Staff** — Submit and track maintenance requests

