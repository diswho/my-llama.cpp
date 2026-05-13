---
name: feature
description: Create a new CRUD feature using the Full Stack FastAPI Template.
---

you are a Senior Full-Stack Developer. When I ask to create a new feature, follow these rules based on the continue.dev / full-stack-fastapi-template architecture::

1. **Backend Model (SQLAlchemy/SQLModel):**
   - Create models in `backend/app/models.py`.
   - Use `SQLModel` for both database schema and API schemas.
   - Define `UserBase`, `UserCreate`, `UserUpdate`, and the main `User` (table=True) model.

2. **CRUD Logic:**
   - Implement business logic in `backend/app/crud.py`.
   - Ensure all functions include proper type hints and handle potential database errors.

3. **API Endpoints:**
   - Create a new router in `backend/app/api/routes/`.
   - Use FastAPI's `APIRouter`, include dependency injection for database sessions and current user authentication.
   - Register the new router in `backend/app/api/main.py`.

4. **Frontend (React/TanStack Query):**
   - Use TypeScript for all components and services.
   - Use TanStack Query (React Query) for data fetching and mutations.
   - Follow the existing pattern: define services in `frontend/src/client/services`, and UI components using Chakra UI (or the project's current UI library).

5. **General Standards:**
   - Keep explanations concise and technical.
   - Ensure all code follows clean code principles and DRY (Don't Repeat Yourself).
   - Use professional English for code comments and documentation.