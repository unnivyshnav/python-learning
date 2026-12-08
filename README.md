# Python & FastAPI Learning Workspace

An interactive, practical learning workspace for an experienced JavaScript developer transitioning to Python and FastAPI. Claude acts as a tutor and code reviewer, not an automatic exercise solver.

## Start here

1. Extract `python-learning.zip`.
2. Open the `python-learning` folder in VS Code or a terminal.
3. Make sure Python and Claude Code are available. Check with `python --version` (or `python3 --version` on Linux/macOS) and `claude --version`. If a command is unavailable, ask the tutor for setup guidance.
4. Start Claude Code from the root of this folder:

   ```bash
   claude
   ```

5. Type **Start session**. Claude Code normally loads `CLAUDE.md` as project instructions; those instructions tell it to read `progress.md` and begin tutoring. If the files are not loaded, explicitly ask it to read both.
6. Write and run your own code. Use **Hint**, **Review**, **Debug**, or **Why** when needed.
7. Type **End session** before leaving. Confirm that `progress.md` was actually updated.

No long startup prompt is required if the instructions are available. A fresh chat can resume using the progress file.

## Workspace layout

```text
python-learning/
├── CLAUDE.md
├── progress.md
├── README.md
├── .gitignore
├── exercises/
│   ├── fundamentals/
│   ├── intermediate/
│   └── advanced/
├── projects/
│   └── fastapi-app/
└── assessments/
```

`CLAUDE.md` defines the teaching method. `progress.md` is the canonical learning checkpoint. Exercises, projects and assessments start empty intentionally, with `.gitkeep` placeholders so Git preserves the folders.

## Daily commands

| Say this to Claude | Purpose |
|---|---|
| Start session | Start or resume from progress.md |
| Hint | Get a small hint |
| Why | Understand underlying behavior |
| Review | Review your code without rewriting it |
| Debug | Guide you through a bug |
| Revise | Practise earlier material |
| Challenge | Test independent understanding |
| Interview | Practise technical questions |
| Progress | Show current competence |
| End session | Save the learning checkpoint |

## Optional GitHub synchronization

You can use the workspace entirely locally. If you also want Claude Chat to access your learning state, create a private GitHub repository and use it as the shared source of truth.

From the workspace root, initialize Git if necessary, review the staged contents and commit:

```bash
git init
git add .
git status
git commit -m "Initialize Python learning workspace"
git branch -M main
```

Create an empty private repository named `python-learning` in your GitHub account. Add its actual remote URL (replace the placeholder):

```bash
git remote add origin https://github.com/YOUR_USERNAME/python-learning.git
git push -u origin main
```

In Claude Chat, create a Python & FastAPI Tutor Project and paste the content of `CLAUDE.md` into Project instructions. If your account supports GitHub project knowledge, connect the repository and select the relevant files. Otherwise upload `CLAUDE.md` and `progress.md` manually and replace the checkpoint after updates.

After each coding session, review and commit your learning changes, push them, and refresh the connected knowledge in Claude Chat if needed. When learning in Claude Chat, request a concise checkpoint at session end and transfer it to `progress.md` if Chat cannot write to the repository. Synchronize before switching environments; avoid overwriting newer progress.

These are manual sync instructions, not a claim that automatic bidirectional sync is configured. Availability and behavior of Claude integrations depend on your account and app version.

## Learning approach

Aim for roughly two hours per day, with most of the time spent coding independently. The tutor adapts the sequence and pace based on evidence of competence. Start building a small FastAPI API once the necessary Python fundamentals are in place.

Keep secrets, credentials, environment files and private data out of Git. This starter intentionally contains no solved exercises, application code, dependencies or installed environment. Add those as part of your lessons.
