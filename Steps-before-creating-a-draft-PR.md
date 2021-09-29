Things to do before a PR in your local system before you check on development environment:

Frontend:

1. Build Bundle: Execute `npm run build:prod` command in "frontend" directory before creating a PR so that we know in advance for breaking changes in the bundle. (This will run commands `npm run test` and `ng test` for step 2 and 3, if you want to run test coverage follow step 1 of backend)
2. In case you want to separately run Angular Frontend Test cases: Change directory to frontend and run command: `ng test`. (Optional)

Backend:

1. Test Cases: Execute `npm run test` command in "backend/packages/Upgrade" directory. Or for the test coverage report, use `npm run test:coverage` in "backend/packages/Upgrade" directory instead of just `npm run test` which will generate the folder named coverage. There will be a file named index.html  which will show you the depth report about the statements, branches, functions etc covered by the testcases. It would be better to see the report after updating the code that whether the new code is covered by the test cases or not.

Testing in playpower repo:
1. Merge PR in development branch of playpower Upgrade github repo using below steps: (in this build and test cases would run as well)

Steps for merging branch into pplupgrade/development repo:

If you don't have added the playpower upgrade repo url, you can check and add using first two commands:

* git remote -v
* git remote add pplupgrade https://github.com/PlaypowerLabs/UpGrade.git (only once for the first PR)
* git fetch --all
* git checkout --track pplupgrade/development (only once for the first PR, else use: git checkout development)
* git merge "YourlocalFixBranchName"
* git push pplupgrade development (you need github access to this repository)
* Check for status of github actions to deploy frontend and backend based on your changes here: https://github.com/PlaypowerLabs/UpGrade/actions
* Check for your changes to reflect on dev environment: https://upgrade-dev.edoptimize.com/login

If all good, you are ready to raise the PR!