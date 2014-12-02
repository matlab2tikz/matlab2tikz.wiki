_We are currently trying out if [git-flow](http://nvie.com/posts/a-successful-git-branching-model/) is a good fit for this project and the integration with FileExchange._
**Whenever the document below says "master", please replace this by "develop" for the time being.**
_The master branch should only be touched in preparation for a release. If we decide to adopt git-flow, this page will be changed accordingly._

# Git Workflow tutorial

Most of us are great MATLAB / Octave / TeX hackers, but not everybody is completely at ease with the `git` version control that we are using. This page is a very short guide to the workflow we adhere to in most cases.
By following this workflow, you minimize the fights you will have with pulling, pushing, and `git` in general.
Of course, if you know the in-and-outs of `git`, feel free to use your own workflow :+1: 

In general, GitHub also has quite an extensive set of tutorials and documentation on `git`. The page you are reading right now only covers common issues we've observed on this repository. So if you have some questions that are not answered here, they are probably tackled on the [GitHub Help](https://help.github.com/) or [GitHub Guides](https://guides.github.com/).

## Starting Out
If you want to make your own changes to the code, you first have to [fork](https://help.github.com/articles/fork-a-repo/) this repository, i.e. make your own copy.

## Writing your code
Before you start to write your code, make sure you have the latest code from the `master` branch:
```bash
git checkout master
git pull matlab2tikz master
```
Then, you want to start a so-called topic branch for whatever feature you are implementing. Let's say we are writing the very imaginative feature "myFeature".
```
git checkout -b myFeature
```
So now, everything is ready for you to do your thing: write your code, `git add` the files and when you have a small piece of code that works well, `git commit` with a nice message. If you can break up your feature into many small commits (that each produce MATLAB code that doesn't throw errors), it's encouraged to do so.

**Why topic branches?**
This is explained in more details [here](https://github.com/dchelimsky/rspec/wiki/Topic-Branches).
For completeness, here are some of the reasons:
* It keeps the `master` branch clean and filled with working code.
* It eases cooperation: when you are working in your `master` branch, it becomes hard for you to `pull` in any new changes we publish to the `nschloe/master` branch. You could get merge conflicts when such a situation occurs and have a little fight with git to get everything sorted out.

## Request a pull
Before you can ask us to pull, you first have to push your changes to your public repo on Github:
```
git push origin myFeature
```
Afterwards, you can do a [pull request](https://help.github.com/articles/using-pull-requests/).

## Wrapping up
After we've incorporated your code, you can get those changes into your own repository.
```
git checkout master
git pull matlab2tikz master
```
If we merged in your topic branch, you are not likely to need it anymore. So we are going to delete it
```
git branch -d myFeature
```