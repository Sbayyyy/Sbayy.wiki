# SBay Code Review Checklist
**Version:** 1.0  
**Last Updated:** October 2025  

Use this checklist during pull requests to ensure consistency, maintainability, and quality across the SBay codebase.  
Each item must be reviewed and confirmed before merging.

---

## General Code Quality
- [ ] **Clear, descriptive names** for variables, methods, and classes.  
- [ ] **Small, focused methods** — one clear responsibility per function.  
- [ ] No unnecessary complexity or deeply nested logic.  
- [ ] Comments used sparingly — code should be self-explanatory.

---

## Asynchronous Practices
- [ ] Async/await used correctly; no blocking calls (`.Result`, `.Wait()`).  
- [ ] **CancellationToken** is passed through all public async methods.  
- [ ] No deadlocks or unhandled exceptions in async code.  
- [ ] Async method names end with `Async`.

---

## Validation & Boundaries
- [ ] **Validation performed at input boundaries** (controllers, DTOs).  
- [ ] Use of **FluentValidation** or equivalent is consistent.  
- [ ] Null checks and data constraints handled gracefully.  
- [ ] No unchecked user input or unsafe deserialization.

---

## Separation of Concerns
- [ ] **No business logic in controllers.**  
- [ ] Controllers delegate to services or use-cases in the Application Layer.  
- [ ] **No infrastructure code** (DB context, repositories) inside controllers or domain logic.  
- [ ] Domain entities are pure and independent of persistence frameworks.

---

## Testing
- [ ] Relevant **unit tests** added or updated.  
- [ ] Integration tests cover new or modified data paths.  
- [ ] Tests follow the **AAA (Arrange–Act–Assert)** pattern.  
- [ ] Tests run cleanly and pass in CI/CD pipeline.  

---

## Logging & Monitoring
- [ ] Logging is **structured** (using placeholders, not string concatenation).  
- [ ] Logs contain useful context but **no PII** (emails, tokens, etc.).  
- [ ] Warnings/Errors logged at appropriate levels.  
- [ ] Sensitive operations are audited or traceable.

---

## Documentation
- [ ] Functionality or API changes reflected in relevant docs (`README`, `API spec`, etc.).  
- [ ] Code-level XML summaries updated where appropriate.  
- [ ] Architecture or behavior changes noted in design docs.  
- [ ] Comments explain **why**, not **what**.

---

## Final Verification
- [ ] Build passes locally.  
- [ ] No new compiler warnings or analyzer issues.  
- [ ] Follows **SBay Coding Guidelines**.  
- [ ] PR description clearly summarizes changes and includes screenshots (if UI).  
- [ ] Reviewer understands the purpose and scope of the change.

---

 **Goal:** After this checklist passes, the code is production-ready, maintainable, and consistent with SBay’s standards.

---
