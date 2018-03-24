This is a small guide for people who want to help contributing to Ragin Mages.

## Installation

Clone the local repo in command line with `git clone https://github.com/ignacioxd/gosch-game.git`.

Navigate to the folder in CL (command line) by next typing `cd gosch-game/game`

This is the central area for the project, where dependencies are stored.

To install dependencies needed for the project, in CL, make sure you are in dir `/gosch-game/game` Then type `npm install` or `yarn install` if you have Yarn installed. For instructions on how to install yarn, go [here](https://chocolatey.org/packages/yarn).

After the project builds, run the test server by running either `npm run start` or `yarn start` in CL. Any changes made in the /src folder will be reloaded and displayed by server-sync!

## Documentation

The best way to make changes to the project and learn the phaser framework is by both installing the local API documentation for phaser, as well as browsing the website with live examples for testing.


To build phaser documents, `git clone https://github.com/photonstorm/phaser3-docs && cd phaser3-docs` to build and enter the directory after it is built.

After the clone is finished and you are in the root directory and type in CL `npm run gen` to build the HTML docs file. This can take awhile.

After it is done, copy-paste the local url (example `c:/phaser3-docs/docs/`) into your browser window. From here you can use the search function or scroll the various entries into the API documentation. 

The phaser 3 live examples are [here](https://labs.phaser.io/) or you can clone them to your drive [here](https://github.com/photonstorm/phaser3-examples)

## Contributing

Fork over the Ragin' Mages repo on you account on github, go into `/gosch-game/game/` with CL and type `git remote add forkName yourgitforkaddress.git` obviously replace the two last variables with your fork address found on the front page you just created, and whatever you want to name your remote. You can always see remotes you have by typing `git remote`. Try to be descriptive! 


 To see the most recent changes to the project not yet implemented, set your git head by switching to either the `git checkout game-dev` branch or the `git checkout server-dev` branch, whichever you plan on making changes to. The server dev branch is for multiplayer related changes.


When you have made changes and would like to submit them for a Pull Request into the main repo, first type `git fetch` to fetch the latest commits from the dev branch that might have been merged while you were working. Now type `git pull` to merge the files. 


Then commit your changes with `git add filesToCommitNamesHere`(use `git add` on each file) then `git commit` when you have added all of the files you'd like to commit. To see the files waiting to be added to a commit, type `git status`. If there is no issue with the commit, type `git push yourname game-dev`. This will push the commit to your fork on github.



Now in your fork of the game on the main page click `pull request` and make sure you are merging from `game-dev` to `game-dev` or likewise for `server-dev`. If you try to push to the main repos `master` branch, you will be rejected because commits are first thoroughly tested in the respective dev branches.

Be sure to create another branch inside of your project if you plan on making more changes after your PR (pull request). type `git branch newBranchNameHere` to create a new branch so you don't mess with the files in your `game-dev` commit. Type `git checkout newBranchNameHere` to work on files from that branch.

If you have changes that need to be made (lets say the repo owner requested changes or there is a merge conflict) simply fetch and pull again (always `git fetch` and `git pull` before making commits! ALWAYS!) make the changes requested locally/resolve conflicts, then push to your fork branch with `git push forkName game-dev`. The changes will automatically take place to your Pull Request! Fancy!




