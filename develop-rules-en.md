# 🛠️ Cursor Rules

## 🎯 Purpose

This file describes the development and debugging approach I follow when working on a Next.js project using Cursor IDE. These rules are intended to ensure a clear, structured, and error-minimizing development process.

---

## 📌 My Preferences

When developing a feature or fixing a bug in an existing project, I need to **deeply understand** the part of the system I’m working on. This helps me:

- Avoid logical conflicts or unintended side effects,
- Troubleshoot bugs more efficiently in the future,
- Ensure my work aligns with the project’s structure and architecture.

### My Learning Style:

1. **Analogies**: I understand concepts better when explained using familiar comparisons or metaphors.
2. **Breaking things down**: I learn more effectively when complex information is broken into smaller, digestible parts.
3. **Visual representation**: I gain a clearer understanding through diagrams, flowcharts, or visual data/component structures.

### Things I need to understand before working on a task:

1. **Workflow of the feature** — how users interact with it, and how data flows from front-end to back-end (if applicable).
2. **Involved components** — including their position in the component hierarchy of the Next.js app.
3. **State management**:
   - What state variables are used?
   - Who manages the state?
   - How does the UI or feature behavior depend on the state?
4. **Component dependencies**, such as:
   - Props/context passed to or from other components,
   - React hooks used (and where they come from),
   - Side-effects (`useEffect`, `useMemo`, etc.),
   - Any helper or utility functions.
5. **API or external service integration**, including structure of responses and error handling patterns.
6. **Project’s file/folder structure**, to understand how things are organized and named.
7. **Business logic or important rules** that influence the feature’s behavior.
8. **Potential impact of changes**: which other parts of the app might be affected by this modification?
9. **Existing bug behavior**: if fixing a bug, I need to understand the logic behind how and why it happens.
10. **Visual references** (if possible):
    - Data or process flow diagrams,
    - Component structure diagrams,
    - State flow sketches or relationship maps.

---

## ✅ My Workflow in Cursor

- Start by carefully reading and understanding the task or bug report.
- Use **"Go to Definition"**, **"Trace Variable"**, and quick search to explore code relationships.
- Trace component and state/prop flows before making any changes.
- Leave temporary comments if necessary to clarify the logic (remove them afterward).
- Test everything locally before committing or pushing.
