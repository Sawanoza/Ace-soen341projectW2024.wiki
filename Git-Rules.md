Branches  
---
- ```main```: Production-ready branch. Can only be merged to using the PR model. Only ```develop``` can be merged to ```main```.  
- ```develop```: Development branch. Can only be merged to using the PR model. Only tasks, user stories, and bug branches can be merged to ```develop```.
- ```TASK-#```: Task branches. Not all tasks need code to be edited, but if you do, please name it according to the Task number.
- ```US-#```: Feature branches. Used to develop new features for the project. Please name it according to the User Story number.
- ```BUG-#```: Used for bug fixing. Please name it according to the Bug number.  

Creating a New Branch  
---
Base all your branches from the ```develop``` branch, to ensure isolation of stable code, encourage experimenting and enforce quality.  
1. Go to your ```develop``` branch
2. Pull all changes that were made
3. Create a new branch based off of ```develop```
4. Go to your new branch and start working from there  

Commits
---
All commits must have a clear summary and description. Follow description template below.
```
Issue #(issue number)

(changes made)
``` 

Making a PR
---
1. Go to our main repository page or from the GitHub Desktop application and click on: ```Pull Requests``` > ```New Pull Request```.
2. Select your source branch to your destination branch (unless you're doing a PR from ```develop``` to ```main```, you're always going to merge to develop as your destination branch).
3. Set your PR description using this template:
```
Closes #(issue number)
```
4. Fix any merge conflicts.
5. At least 1 collaborator has to approve the PR before it gets merged.  

Bugs
---
### Handling Bug Reports
- When creating a bug issue, ensure to describe it properly and adding the right label.
- Present the bug during meetings.

### Bug Strategies
Strategy #1: ```Fix it now```
- if it breaks UX
- if it breaks web application
- Immediately added to the current sprint and a person must be assigned to fix it

Strategy #2: ```Fix it later```
- if it doesn't break UX
- Doesn't need immediate attention and can be fixed in future sprints