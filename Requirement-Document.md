# Product Requirements Document (PRD)
**Project:** SBay – Regional Marketplace Platform  
**Version:** 1.0  
**Author:** Mohamad Arabi  
**Last Updated:** October 2025  

---

## 1. Overview
**Purpose:**  
SBay is a regional marketplace inspired by eBay, designed for **local buyers and sellers** to trade safely and efficiently.  
It emphasizes **trust, simplicity, and flexibility** while maintaining a modular, database-agnostic backend.

**Objective:**  
Deliver an MVP that supports user registration, listings, shopping carts, search, and basic payment integration.

---

## 2. Goals & Non-Goals

### 🎯 Goals
- Provide a secure, user-friendly platform for local trading.  
- Enable seamless creation, browsing, and purchase of listings.  
- Maintain a database-agnostic backend (via `IDataProvider`).  
- Integrate flexible authentication (Firebase/JWT).  
- Support modular architecture for future scaling (e.g., payments, ratings).

### 🚫 Non-Goals
- No global shipping or multi-country support in MVP.  
- No advanced analytics dashboard initially.  
- No internal messaging or chat in version 1.0.

---

## 3. User Stories

| # | Role | Goal | Benefit |
|---|------|------|----------|
| 1 | Buyer | Browse listings by category or keyword | Find products easily |
| 2 | Buyer | Add items to cart and view subtotal | Prepare purchases conveniently |
| 3 | Buyer | Checkout securely with payment | Complete purchases confidently |
| 4 | Seller | Create and manage listings | Sell products to local buyers |
| 5 | Seller | View sales history | Track performance |
| 6 | Admin | Moderate listings and users | Maintain platform trust |
| 7 | User | Register and login via Firebase | Access personal account and cart |
| 8 | System | Calculate totals automatically | Ensure accurate pricing |

---

## 4. Functional Requirements

### 4.1 Authentication & User Management
- Users can register, log in, and manage their account.  
- Firebase or JWT authentication supported.  
- Email must be unique and verified.  
- Roles: Buyer, Seller, Admin.

### 4.2 Listings
- Sellers can create, edit, and delete listings.  
- Each listing contains:
  - Title, Description, Category, Condition, Price (Money type), Quantity, and optional Image URL.  
- Buyers can search and filter listings by:
  - Category, Region, Price range, Keywords.  
- Listings show seller info, rating, and availability.

### 4.3 Shopping Cart
- Buyers can add or remove listings from their cart.  
- Cart totals update dynamically (subtotal, tax, shipping, discount, total).  
- Enforces single-currency rule.  
- Data persists per user (via CartService + IDataProvider).  

### 4.4 Checkout & Payment
- Buyers can initiate checkout from the cart.  
- Payment gateway abstraction (mocked for MVP).  
- Confirmation screen after successful payment.  
- Orders stored for recordkeeping.

### 4.5 Search System
- Search supports partial matches (“screw thingy” → screws, bolts, tools).  
- Backed by simple ML-powered semantic ranking (TF-IDF / embeddings).  
- Caches popular queries for performance.

### 4.6 Ratings & Reviews (Post-MVP)
- Buyers can rate sellers after a transaction.  
- Ratings affect search ranking and trust badges.

### 4.7 Admin Tools
- Admin can view all listings and users.  
- Admin can deactivate listings or ban users.  
- Admin dashboard optional (JSON API for now).

---

## 5. Non-Functional Requirements

| Category | Requirement |
|-----------|-------------|
| **Performance** | API response time < 300ms for 95% of requests |
| **Scalability** | System supports pluggable data providers (EF, Dapper, Mongo) |
| **Security** | JWT/Firebase token validation; password hashes only |
| **Availability** | Target uptime: 99% |
| **Extensibility** | New features (ratings, chat) can be added without refactoring core layers |
| **Maintainability** | Follows 3-layer architecture: Presentation → Application → Persistence |
| **Localization** | Supports English and local regional formats |

---

## 6. Dependencies

| Dependency | Purpose |
|-------------|----------|
| **.NET 8** | Backend API and Application Layer |
| **Next.js** | Frontend |
| **EF Core / Dapper** | Database access |
| **Firebase Auth / JWT** | Authentication |
| **PostgreSQL / SQLite** | Database storage |
| **Docker** | Deployment |
| **FluentValidation** | Request validation |
| **Swagger** | API documentation |

---

## 7. Acceptance Criteria
✅ User can sign up and log in successfully.  
✅ Sellers can create listings and view them in their profile.  
✅ Buyers can search and add listings to their cart.  
✅ Cart correctly calculates totals and tax.  
✅ Checkout flow records an order.  
✅ Admin can moderate listings.  
✅ System remains responsive under 500 concurrent users.

---

## 8. Risks & Mitigation

| Risk | Likelihood | Mitigation |
|------|-------------|-------------|
| Authentication complexity (Firebase vs JWT) | Medium | Abstract via `IAuthenticator` interface |
| DB inconsistency due to multiple providers | Medium | Enforce contracts via `IDataProvider` and tests |
| Fraudulent listings | High | Admin tools and user verification |
| Performance with search | Medium | Add caching and index optimization |
| Payment integration | Low | Use mock provider for MVP |

---

## 9. Future Enhancements
- Add chat between buyers and sellers.  
- Integrate real payment gateway (Stripe, PayPal).  
- Add ML-based personalized recommendations.  
- Mobile app version using Flutter.  
- Add event-driven architecture for async notifications.

---

## 10. Revision History

| Version | Date | Author | Changes |
|----------|------|--------|----------|
| 1.0 | Oct 2025 | Mohamad Arabi | Initial PRD for SBay MVP |

---
