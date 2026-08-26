# SIH 2026 — Team Branching & Contribution Guidelines

Welcome to the SIH 2026 project repository! To keep our codebase clean and collaborative, we follow a feature-branch workflow rooted in `main`.

---

## 🌿 Branch Structure

```text
main (Production / Stable root)
  │
  ├── feature/frontend
  ├── feature/backend
  ├── feature/ai-service
  └── feature/database
```

- **`main`**: Production & presentation-ready stable branch. Direct pushes to `main` are restricted. All changes to `main` are merged via Pull Requests.
- **Feature Branches**: Dedicated branches for each core module:
  - `feature/frontend`
  - `feature/backend`
  - `feature/ai-service`
  - `feature/database`

---

## 🚀 Daily Workflow for Team Members

### 1. Start New Work
Always pull the latest changes from `main` before starting:
```bash
git checkout main
git pull origin main
git checkout feature/your-module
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
git push origin feature/your-module
```
Then navigate to [GitHub Repository](https://github.com/shashwat05-stack/SIH-2026) and open a **Pull Request (PR)** targeting `main`.

---

## 🛡️ Recommended Repository Protection Settings on GitHub

The repository owner should configure the following on GitHub under **Settings > Branches > Add branch ruleset**:

1. **Target Branch**: `main`
2. **Rules**:
   - ✅ **Require a pull request before merging**
   - ✅ **Require at least 1 approval** from team members
   - ✅ **Restrict direct pushes** to `main`
