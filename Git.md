# Basics

## General 

move back one directory

    $ cd ..

Update master branch

1)    $ git checkout master

2)    $ git fetch origin - p

3)    $ git reset --hard origin/master

4)    $ git log

* NOTE: git fetch origin can be executed on any branch

## Branch

create new branch

    $ git checkout -b <local_branch_name>

delete branch

    $ git branch -d <local_branch_name>


display full list of git branches

    $ git branch -a

Push local branch 

    $ git push origin <local_branch_name>

History

view the history

    $ git log


Switch branches

    $ git checkout <local_branch_name>

## Other 

[Setting up Drupal environment in AWS](https://github.com/Marie-L/Intro/wiki/Setting-up-drupal-environment-in-AWS)