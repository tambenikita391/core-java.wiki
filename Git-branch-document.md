**# ** Introduction to Git Branch****

Branching means diverging from the mainline and continue to work separately without messing with the mainline.
 
## # ➤Branch:
When you make a commit, Git stores a commit object that contains a pointer to the snapshot of the content you staged. When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes. This makes it harder for unstable code to get merged into the main code base, and it gives you the chance to clean up your future's history before merging it into the main branch.

### # ➤How it works:
It's important to understand that branches are just pointers to commits. When you create a branch, all Git needs to do is create a new pointer, it doesn’t change the repository in any other way. 

 Then, you create a branch using the following command:
git branch login 
The repository history remains unchanged. All you get is a new pointer to the current commit:
Create new branch Note that this only creates the new branch. To start adding commits to it, you need to select it with git checkout, and then use the standard git add and git commit commands.

## Basic Branching and Merging
Let’s go through a simple example of branching and merging with a workflow that you might use in the real world. You’ll follow these steps:

1)Do some work on a website.

2)Create a branch for a new user story you’re working on.

3)Do some work in that branch.

At this stage, you’ll receive a call that another issue is critical and you need a hotfix. You’ll do the following:

1)Switch to your production branch.

2)Create a branch to add the hotfix.

3)After it’s tested, merge the hotfix branch, and push to production.

4)Switch back to your original user story and continue working.

## ➤Common commands:
i) List all of the branches in your repository⇒
 (git branch)
ii) Create a new branch⇒
 (git branch )
iii) check the status of the current branch==> 
(git status)
iv) we will commit message to the branch⇒
 (git commit -m "<your message>")
v) switching/changing branch⇒
 (git checkout <branch>)
vi) If you really want to delete the branch (e.g., it’s a failed experiment), you can use the capital -D flag ==> 
(git branch -D <branch>) 
This deletes the branch regardless of its status and without warnings, so use it judiciously.
vii) The previous commands will delete a local copy of a branch. The branch may still exist in remote repos. To delete a remote branch execute the following.==> 
(git push origin --delete <branch> )


### ➤Merge int git:
Actually, branches can have sub-branches so you might be merging your branch into some other branch instead of the master branch. Just remember that merges always take one branch and merge it into a target branch, whatever that branch may be. If you want to merge your master branch into another branch, you can even do that too.
OR

Merging is Git's way of putting a forked history back together again. The git merge command lets you take the independent lines of development created by git branch and integrate them into a single branch.






