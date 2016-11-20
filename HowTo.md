Welcome to the Miui8_Patchrom_z3c wiki!

## Requierments

Used Linux Distro "Fedora 24" for this Guide

Linux CLI knowledge, dnf or apt-get knowledge, nano, vim, bash, git


## How To Git upload Project

> git config --global user.email "your@email.com"
 
> git config --global user.name "saosin"

> ssh-keygen -t rsa -C "your@email.com"


copy to github account ssh rsa key !

Test connection

> ssh -T git@github.com

add  remote project

> echo "# Miui8_Patchrom_z3c" >> README.md

> git init

> git add README.md

> git commit -m "first commit"

> git remote add origin git@github.com:saosin/Miui8_Patchrom_z3c.git

> git commit -m "first commit"

> git remote add origin git@github.com:saosin/Miui8_Patchrom_z3c.git

Push files to "master" branch

> git push -u origin master

Change branch to "CM13"

> git checkout -b cm13

Push files to "cm13" branch

> git push -u origin cm13

## How To Miui v8 Project

### Choose Baserom & Kernel
### make workspace
### make firstpatch
### make secondpatch
### make fullota

### assets

### adb logcat