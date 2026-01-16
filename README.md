# 📌 Cherry-Pick a Commit from One Repo to Another (Windows)

A step-by-step guide to cherry-pick a specific commit from `prctc_1` to `prctc_2` while preserving the original author information.

---

## ✅ Prerequisites

- Both `prctc_1` and `prctc_2` folders are Git repositories
- You want to copy a commit without changing the author

---

## 🔹 STEP 1: Navigate to Target Repository

Open your terminal and change directory to the target repository where you want to apply the commit:

```bash
cd "C:\Users\dell\Documents\git learn\prctc_2"
```

---

## 🔹 STEP 2: Add Source Repository as Temporary Remote

Add the source repository as a temporary remote named `prctc1`:

```bash
git remote add prctc1 "C:\Users\dell\Documents\git learn\prctc_1"
```

> ⚠️ **Important**: Always use quotes if the path contains spaces

---

## 🔹 STEP 3: Fetch Commits from Source Repository

Fetch all commits from the source repository:

```bash
git fetch prctc1
```

This downloads the commit history from `prctc_1` without merging it into your current branch.

---

## 🔹 STEP 4: View Available Commits

View the commits from the source repository to identify which one you want to cherry-pick:

```bash
git log prctc1/main --oneline
```

**Example output:**

```
4913da5 add name
c0f7742 add greetings
```

Copy the commit hash (e.g., `4913da5`) that you want to cherry-pick.

---

## 🔹 STEP 5: Cherry-Pick the Required Commit

Apply the specific commit to your current branch:

```bash
git cherry-pick 4913da5
```

**What happens:**
- ✔ Commit is applied to your current branch
- ✔ Original author information is preserved
- ✔ A new commit hash is created in `prctc_2`

---

## 🔹 STEP 6 (Optional): Verify the Cherry-Pick

Check that the commit was successfully applied:

```bash
git log --oneline -3
```

View the details of the cherry-picked commit:

```bash
git show HEAD
```

---

## 🔹 STEP 7: Remove Temporary Remote (IMPORTANT)

Clean up by removing the temporary remote:

```bash
git remote remove prctc1
```

This prevents confusion in future operations and keeps your remote list clean.

---

## ✅ DONE 🎉

You have successfully cherry-picked a commit from `prctc_1` to `prctc_2` while preserving the original author information!

---

## 📝 Notes

- Cherry-picking creates a **new commit** with a different hash in the target repository
- The **author** and **commit message** are preserved from the original commit
- If there are conflicts during cherry-pick, Git will pause and allow you to resolve them manually
- You can cherry-pick multiple commits by listing multiple hashes: `git cherry-pick <hash1> <hash2>`

---

## 🔧 Troubleshooting

**Conflict during cherry-pick?**

1. Resolve conflicts in the affected files
2. Stage the resolved files: `git add <file>`
3. Continue cherry-pick: `git cherry-pick --continue`

**Want to abort?**

```bash
git cherry-pick --abort
```

---

## 📚 Additional Resources

- [Git Cherry-Pick Documentation](https://git-scm.com/docs/git-cherry-pick)
- [Git Remote Documentation](https://git-scm.com/docs/git-remote)
