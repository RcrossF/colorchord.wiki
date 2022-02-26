This project takes input sound captured from a laptop or embedded device, processes the signal to extract the notes being played, and offers a few cool ways to visualize the sound. It's all written in C to be extremely fast and lightweight, and to be able to run on the esp8266 microcontroller. We chose this project because it is cool, complex, has build scripts using make, and is not currently set up for continuous integration on GitHub. The original repo can be found [here](https://github.com/cnlohr/colorchord).

## Migration to CI
To migrate to CI, we first created a workflow to run the build scripts when a push or pull request is made which helps find any potential bugs or problems quicker to improve the speed that the software updates can be released and to allow these issues to be addressed sooner. This used matrix builds to build on two different Ubuntu versions and Windows. 

Since the original repo had instructions on how to build the project implementing the build scripts was fairly straightforward as it just required running the given commands and making sure that appropriate packages were installed beforehand. That being said, one challenge was encountered with building the Ubuntu versions. Initially an error was encountered as shown below. 

![image](https://user-images.githubusercontent.com/48737488/155828698-0d8ee209-b0fe-4379-bfe2-a2e1959a7721.png)

This ended up being easy to overcome as someone had encountered a similar error before who's fix was documented online in the issues of a repository using the same library the project we were working on uses [cntools/cnping/issues/73](https://github.com/cntools/cnping/issues/73)(cntools/cnping/issues/73). We were then able to successfully build the repository by adding an additional step to the workflow to run the fix as shown in [this commit](https://github.com/RcrossF/colorchord/commit/ee7bb5ebe656c862a80e31179358bcf2647a1d05).

## We created the following CI workflows:
1. Run a matrix build for merged builds to build for linux and windows. This workflow can be found [here](https://github.com/RcrossF/colorchord/blob/master/.github/workflows/build.yml)

2. Auto tag approved PRs with an approved tag. This workflow is triggered on a pull request review and if the review has a minimum of 1 approvals then it adds an "approved" label to the pull request. To make this workflow we used pullreminders/label-when-approved-action@master. This workflow can be found [here](https://github.com/RcrossF/colorchord/blob/master/.github/approval-workflow.yml) 

3. Auto add specific reviewers to PRs when they are made. This workflow is triggered by a pull request and adds michellejwatson, RcrossF, and owenjaques as reviewers to the pull request. It uses a GitHub personal token to add commits to the pull request and it is set to re-request reviews from the listed users each time commits are made to the pull request. This workflow is useful for continuous integration since when specific users need to be reviewing each new pull request it is useful to automate the requesting of reviews. This workflow uses madrapps/add-reviewers@v1 which is released under the MIT License so we have added a copy of this license to our repository. This workflow can be found [here](TODOlink) 

## CI change scenario
1. A change is committed and pull request is made for the change.
2. The build workflows are automatically run and the project is compiled on each supported OS.

![image](https://user-images.githubusercontent.com/48737488/155828998-c8c895da-87fc-4dfb-85cc-c0f6412c88d6.png)

3. The workflow to add reviewers is run and reviewers are automatically added. 

![image](https://user-images.githubusercontent.com/48737488/155829024-b7dc3c1a-7655-42eb-82f1-792598f1a8c1.png)

4. After a user approves the request, the workflow to add a label is ran. 

![image](https://user-images.githubusercontent.com/48737488/155829155-c6a00316-4d01-41ba-b2d1-99620d37eaa5.png)

## Work Log
The work log for the entire project can be found in the activity tab [here](https://github.com/RcrossF/colorchord/projects/1) (Menu -> Activity) Although it is not fully reflective of the work done, since a lot of the tasks were done during group meetings where all members were attending and we were consulting with each other often. 