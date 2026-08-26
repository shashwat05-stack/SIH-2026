# SIH 2026 — Team Branching & Contribution Guidelines

Welcome to the SIH 2026 project repository! To keep our codebase clean, stable, and collaborative, we follow a Git Feature-Branch workflow.

---

## 🌿 Branch Structure

- **`main`**: Production & presentation-ready stable branch. Direct pushes to `main` are restricted. All changes to `main` must come from `develop` via Pull Requests.
- **`develop`**: Integration branch for ongoing team development. Active feature branches are merged here.
- **Feature / Fix Branches**: Branch off from `develop` for all new work.

### Branch Naming Conventions
- `feature/<module>-<description>` (e.g., `feature/frontend-login`, `feature/ai-model-serving`)
- `bugfix/<module>-<description>` (e.g., `bugfix/backend-auth-token`)
- `docs/<description>` (e.g., `docs/api-spec`)

---

## 🚀 Daily Workflow for Team Members

### 1. Start New Work
Always pull the latest changes from `develop` before creating your branch:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
```

### 2. Make & Commit Changes
Write clean commits with descriptive messages:
```bash
git add .
git commit -m "feat(module): add clear description of change"
```

### 3. Push and Open a Pull Request
Push your feature branch to GitHub:
```bash
git push -u origin feature/your-feature-name
```
Then navigate to [GitHub Repository](https://github.com/shashwat05-stack/SIH-2026) and open a **Pull Request (PR)** targeting `develop`.

---

## 🛡️ Recommended Repository Protection Settings on GitHub

The repository owner should configure the following on GitHub under **Settings > Branches > Add branch ruleset**:

1. **Target Branches**: `main` and `develop`
2. **Rules**:
   - ✅ **Require a pull request before merging**
   - ✅ **Require at least 1 approval** from team members
   - ✅ **Restrict direct pushes** to `main`
   - ✅ **Require status checks to pass** before merging (if CI/CD is enabled)

---

## 📂 Project Structure Overview

- `ai-service/`: Machine Learning / AI backend scripts and models.
- `backend/`: Core backend application & APIs.
- `frontend/`: User interface / Web application.
- `database/`: Schema migrations, seed data, and database configuration.
