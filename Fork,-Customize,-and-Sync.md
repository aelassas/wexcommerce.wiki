This guide shows you how to fork the wexCommerce repository, make your own changes, and keep your version up to date with the official repository.

1. **Fork** the repository on GitHub:  
   [https://github.com/aelassas/wexcommerce](https://github.com/aelassas/wexcommerce)

2. **Clone** your fork:
   ```bash
   git clone https://github.com/your-username/wexcommerce.git
   cd wexcommerce
   ```

3. **Add the original repository as an upstream remote**:
   ```bash
   git remote add upstream https://github.com/aelassas/wexcommerce.git
   ```

4. **Fetch the latest changes** from the original repo and **merge** them into your `main` branch:
   ```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   ```

5. Create a new branch for your custom changes:
   ```bash
   git checkout -b my-custom-feature
   ```

If you're just making small quick changes, working directly on `main` might be simpler initially. But for ongoing customization or multiple features, branching is the safer, cleaner approach.

To keep your custom branch in sync with the latest upstream `main`, do this regularly:
```bash
# Fetch upstream changes
git fetch upstream

# Switch to your main branch and update it
git checkout main
git merge upstream/main

# Switch back to your custom branch
git checkout my-custom-feature

# Merge the updated main into your branch
git merge main
```
This way, your feature branch stays up to date with the official project without losing your changes.