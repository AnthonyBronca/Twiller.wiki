# Git Flow



## Creating a new "main"
Twill will work as "main" without altering the real main. User should pull from twill and merge twill into their working branches using the following commands:

1. update twill branch on changes using:
- `git checkout twill`
- `git pull`

2. update user working branch using:
- `git checkout <name of branch you want to work on>`
- `git merge twill`

3. when updating your branch to twill use these commands:
- `git add .`
- `git commit -m "insert your detailed comment here"`
- `git push`

4. on GitHub use a pull request for your updated branch to twill:
- click pull requests
- click request pull next to your branch that was recently pushed
- on the top left, change "main" to "twill"
- add details on what you changed
- request a pull



5. Updating the real main + heroku
- once satisfied with the current state of the "twill" branch, create a pull request from twill to main
- add detailed notes
- review and merge
- check heroku for updates
- do not delete the twill branch!!!
- redo step 1 