### Steps to creating a branch, and making a pull request ( PR ).

1. git checkout master ----> make sure you are on the master branch. 
2. git pull ----> pulls the most recent version of master, so you new branch is up to date. 
3. git branch ----> create a new branch with format Name/ ----> ex: Rami/login-feature
4. git checkout ----> checkout your newly created branch 
5. _Make Changes_
6. git add ----> stage all changes 
7. git status ----> check current branch status 
8. git commit -m "" ----> commit changes to your local branch 
9. git push origin ----> pushes changes to your remote branch to be merged into master 
10. In Github, make a pull request (branches > active branches > > new pull request)
11. When done with branch( PR HAS BEEN MERGED INTO MASTER), delete it 
* delete it locally using: git branch -d
* delete remote branch in github "branches" section 

- Steps 3 & 4 can be combined into a single command: git checkout -b ----> this creates a new branch and switches to it 
- if you wish to only stage some files ( not all ): git add 
