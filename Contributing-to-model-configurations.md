Each of the ACCESS-OM2 model configurations are in separate repositories.

To contribute changes to a model configuration follow these steps:

## 1. Create GitHub account

If you do not already have an account on GitHub, [follow the instructions to create one](https://help.github.com/articles/signing-up-for-a-new-github-account/).

## 2. Fork repository

Navigate to the GitHub page for the model configuration to which you wish to contribute, and [fork it](https://help.github.com/articles/fork-a-repo/).

## 3. Clone repository

Navigate to the GitHub page for the fork made above and [clone it](https://help.github.com/articles/cloning-a-repository/).

Add the original OceansAus repository as a remote:
    git remote add upstream <url>

## 4. Run and test configuration

Create a new branch and check it out, e.g.

    git branch run
    git checkout run

Run the model as you would normally with payu run logging enabled. It might be necessary to alter the path to the executable when there are code updates.

## 5. Contributing changes back

When the model is at a point where changes need to be contributed back it is necessary to create a new branch with a clean commit history. The recommended steps are:

* Checkout the master branch and get latest updates:

    git checkout master
    git pull

* Create a new branch, e.g.

    git branch clean
    git checkout clean

* Determine which files have changed in the run directory compared to the master branch

    git diff run master

* Get updated files from the run config into the clean branch, do this for each filename. 

    git checkout run <filename>
    git add <filename>

* Commit changes to the clean branch. Depending on changes and what users wish to do, do one commit for all the changes, or commit for each changed file

    git commit -m "Commit message"

* Push clean branch back to forked repo

    git push origin new

* Issue a [pull request from the new branch back to the upstream repo](https://help.github.com/articles/creating-a-pull-request-from-a-fork/)

