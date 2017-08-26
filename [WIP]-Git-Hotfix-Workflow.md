## Hotfix workflow recipe
  1. Create a hotfix branch of master `hotfix-NAME-OF-BUG`

  2. After fixing the bug, push branch, and create a PR targeting master

  3. Once PR has been code reviewed and approved, merge (admin has to trigger the merge)

  4. Create another PR from `hotfix-NAME-OF-BUG` targeted for development

  5. Fix whatever conflicts, and merge