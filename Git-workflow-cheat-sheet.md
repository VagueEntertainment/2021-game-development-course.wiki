1. Create a note in your project
2. Convert your note to an issue
3. Move the issue you wish to work on into "In Progress"
4. Create and checkout a branch with a title that matches the issue (doesn't have to be the same,but its a good idea)
```
git branch <issue_name>
git checkout <issue_name>
```
Substitute <issue_name> with your issue

5. Work on the issue (and only that issue)
6. Add and commit your changes
```
git add * 
git commit -m "short description of the stuff you did" 
git push
```
You don't have to push every commit, or finish the issue every time you sit down. However, it is a good idea to commit and push all changes before going on to another branch.

7. Merge branch into main
8. Delete branch
9. Move back to the main branch

```
git checkout main

```

