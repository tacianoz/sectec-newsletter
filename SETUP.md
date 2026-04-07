# Setup — first-time push to GitHub

The remote repository has already been created at:
**`git@github.com:tacianoz/sectec-newsletter.git`**

To initialise the local repo and push everything for the first time:

```bash
# 1. Go into the project folder
cd path/to/sectec-newsletter

# 2. Initialise git
git init
git branch -M main

# 3. Add the remote
git remote add origin git@github.com:tacianoz/sectec-newsletter.git

# 4. Stage and commit everything
git add .
git commit -m "Initial commit — newsletter editor, contacts, structure"

# 5. Push
git push -u origin main
```

If the remote already has a commit (e.g., a default README created by GitHub), you'll need to pull first with allow-unrelated-histories:

```bash
git pull origin main --allow-unrelated-histories
# resolve any conflicts (likely just the auto-generated README)
git push -u origin main
```

After this initial setup, the monthly workflow is just:

```bash
# After producing issue #00X
git add issues/00X/
git commit -m "Issue #00X — [Month Year]"
git push
```

And, when processing unsubscribes:

```bash
git add contacts/contacts.xlsx
git commit -m "Update contact list"
git push
```

That's it. You can delete this `SETUP.md` file after the first successful push.
