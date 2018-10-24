# Basics

## General 

move back one directory

    $ cd ..

check status

    $ git status

to add updated files

    $ git add <file_path>

to undo git add and remove file from staging

    $ git reset <file_path>

to save changes and add a comment

    $ git commit -m "<first commit>"

To show file the differences of files not yet staged

    $ git diff

To show differences between staged files and the last file version

    $ git diff --staged

to check the differences between branches

    $ git diff <branch_name> <other_branch_name>

to see the history of activity/ git commands on that branch

    $ history

to see the last 10 commands

    $ history 10

Update master branch

    $ git checkout master

    $ git fetch origin -p

    $ git reset --hard origin/master

    $ git log

NOTE: 

    $ git fetch origin 

can be executed on any branch

## Create repositories 

to create a new repo

    $ git init <project_name>

to download an existing repo with it's version history

    $ git clone <URL>

## Branch

create new branch

    $ git checkout -b <local_branch_name>

delete branch

    $ git branch -d <local_branch_name>


display full list of git branches

    $ git branch -a

to check current branch

    $ git branch

Push local branch 

    $ git push origin <local_branch_name>


view the history

    $ git log


Switch branches

    $ git checkout <local_branch_name>

Remove file from staging

    $ git rm <file_name>

## Cheat Sheet

[Git Cheat Sheet](https://eur02.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftry.github.io%2F&data=02%7C01%7Cml_annan%40hotmail.com%7C932bf34743cf491115ca08d53745059b%7C84df9e7fe9f640afb435aaaaaaaaaaaa%7C1%7C0%7C636475691956966904&sdata=urCx38ZROxFOeroclUouXErq51r%2FAZZlupSY98sZzCk%3D&reserved=0)

## Other 

[Setting up Drupal environment in AWS](https://github.com/Marie-L/Intro/wiki/Setting-up-drupal-environment-in-AWS)