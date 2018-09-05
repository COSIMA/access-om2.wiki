# How to Contribute

## How to update this wiki

The wiki attached to a public repository can be edited by anyone. Just navigate to the page you wish to edit and click on the 'edit' button on the top right hand side.

## Understanding the repository layout

This project is arranged into several repositories that are linked together using git [[submodules|http://git-scm.com/docs/git-submodule]]. The access-om2 repository is the parent, with other repositories embedded within it. The parent repository also contains experiment configurations and regression tests.

When you clone access-om2, the matching versions of MOM5, CICE and libaccessom2 are known by git and can be downloaded also.

## Contributing changes to the accessom2 repository

**CAUTION: OUT OF DATE!** SEE [ISSUE 42](https://github.com/OceansAus/access-om2/issues/42#issuecomment-346602379)

Each of the ACCESS-OM2 model configurations are in separate repositories.

To contribute changes to a model configuration follow these steps:


### 1. Create GitHub account

If you do not already have an account on GitHub, [follow the instructions to create one](https://help.github.com/articles/signing-up-for-a-new-github-account/).

### 2. Fork repository

Navigate to the GitHub page for the model configuration to which you wish to contribute, and [fork it](https://help.github.com/articles/fork-a-repo/).

### 3. Clone repository

Navigate to the GitHub page for the fork made above and [clone it](https://help.github.com/articles/cloning-a-repository/).

Add the original OceansAus model configuration repository that was forked **from** as a remote. In this case it is called upstream:

    git remote add upstream <url>

### 4. Run and test configuration

Create a new branch for each experiment and check it out, e.g.

    git branch expt
    git checkout expt

where 'expt' is a descriptive name you give for this configuration. Run the model as you would normally with payu run logging enabled (i.e. put 'runlog: True' at the end of config.yaml). It might be necessary to use hashexe.sh to alter the path to the executable when there are code updates.

### 5. Contributing changes back

When the model is at a point where changes need to be contributed back it is necessary to create a new branch with a clean commit history. The recommended steps are:

Checkout the master branch and get latest updates:

    git checkout master
    git pull

Create a new branch, e.g.

    git branch clean
    git checkout clean

Determine which files have changed in the expt branch compared to the master branch

    git diff expt master

Get updated files from the expt branch into the clean branch, do this for each file: 

    git checkout expt <file>
    git add <file>

Commit changes to the clean branch. 

    git commit -m "Commit message"

Depending on changes and what users wish to do one commit for all the changes may suffice, or separate commits after each changed file is staged (the "add" command).

Push clean branch back to forked repo

    git push origin clean

Issue a [pull request from the clean branch on your fork back to the upstream repo](https://help.github.com/articles/creating-a-pull-request-from-a-fork/).

Please remember that these commits will be to a shared model configuration which should be suitable for anyone to use. For this reason please do not commit anything that uses hard-coded paths to files, or references specific project IDs. In particular be very careful when committing `config.yaml` files. Any changes should be of universal benefit, not specific to one configuration.
