Here are some collected command lines and SQL snippets that have proven useful during development of Overview

### Connect to the dev database

### Turn tooltips back on for a particular use
``UPDATE "user" SET tree_tooltips_enabled = TRUE WHERE email = 'user@useremail.com';

### Really, really clean
Run the `auto/clean-fully.sh` script. Cleans up "everything SBT ever did."



