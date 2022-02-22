This project takes input sound captured from a laptop or embedded device, processes the signal to extract the notes being played, and offers a few cool ways to visualize the sound. It's all written in C to be extremely fast and lightweight, and to be able to run on the esp8266 microcontroller. We chose this project because it is cool, complex, has build scripts using make, and is not currently set up for continuous integration on GitHub. The original repo can be found [here](https://github.com/cnlohr/colorchord).

## TODO: Migration to CI
To migrate to CI, we first created a workflow to run the build scripts when a push or pull request is made which helps find any potential bugs or problems quicker to improve the speed that the software updates can be released and to allow these issues to be addressed sooner. This used matrix builds. 
^TO DO: add the challenges and solutions that were needed to make this build workflow

## We created the following CI workflows:
1. Run a matrix build for merged builds to build for linux and windows. This workflow can be found [here](https://github.com/RcrossF/colorchord/blob/master/.github/workflows/build.yml)

2. Auto tag approved PRs with an approved tag. This workflow is triggered on a pull request review and if the review has a minimum of 1 approvals then it adds an "approved" label to the pull request. To make this workflow we used pullreminders/label-when-approved-action@master. This workflow can be found [here](https://github.com/RcrossF/colorchord/blob/master/.github/approval-workflow.yml) 

3. Auto add specific reviewers to PRs when they are made. This workflow is triggered by a pull request and adds michellejwatson, RcrossF, and owenjaques as reviewers to the pull request. It uses a GitHub personal token to add commits to the pull request and it is set to re-request reviews from the listed users each time commits are made to the pull request. This workflow is useful for continuous integration since when specific users need to be reviewing each new pull request it is useful to automate the requesting of reviews. This workflow uses madrapps/add-reviewers@v1 which is released under the MIT License so we have added a copy of this license to our repository. This workflow can be found [here](TODOlink) 

## TODO: CI change scenario
1. Change is committed and pull request is made for the change 
* add screenshot 
2. Workflow 1 is ran
* add screenshot of build success 
3. Workflow 3 is ran
* add screenshot of the three users reviewer requests 
4. After user approves the request, workflow 2 is ran
* add screenshot of pull request labeled approved 

## Work Log
The work log for the entire project can be found in the activity tab [here](https://github.com/RcrossF/colorchord/projects/1) (Menu -> Activity) Although it is not fully reflective of the work done, since a lot of the tasks were done during group meetings where all members were attending and we were consulting with each other often. 