# CareFlow HMS — Eclipse Edition

Eclipse-compatible Spring Boot Maven project with a React/Vite frontend.

## Requirements
- Eclipse IDE with Maven Integration (m2e)
- JDK 17
- Node.js 20+ and npm

## Import into Eclipse
1. Extract this archive.
2. In Eclipse, select **File → Import → Maven → Existing Maven Projects**.
3. Select the extracted `hms-starter` project directory (the folder containing `pom.xml`).
4. Confirm the Maven project is detected and click **Finish**.
5. If needed, right-click the project → **Maven → Update Project**.

## Run backend
Run `src/main/java/com/example/hms/HmsApplication.java` as a Java Application or Spring Boot App.

- Backend: `http://localhost:8080`
- API base: `http://localhost:8080/api/v1`
- H2 console: `http://localhost:8080/h2-console`

## Run frontend
Open a terminal in the `frontend` directory:

```bash
npm install
npm run dev
```
Open the Vite URL shown (normally `http://localhost:5173`).

## Frontend role access controls
- Administrator, Doctor, Nurse: edit/delete patient records
- Administrator only: add/edit/remove staff profiles and access roles; audit log access
- Cashier: create invoices and mark invoices paid
- Administrator and Receptionist: change bed status
- Administrator and Receptionist: register patients

The role selector is an interface-level role preview. This project currently uses in-memory UI state and illustrative records. The backend does not yet enforce authenticated role permissions; patient/staff/billing/bed changes are not persisted across frontend refreshes. It is not suitable for real patient data or clinical use until authentication, server-side authorization, persistence, validation, and security review are implemented.

