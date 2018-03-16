# Guide to getting the stack-demo app working 

### This is a work in progress. Sometimes new users will have issues which haven't been encountered previously. Feel free to add or comment in this wiki page if you have problems or different solutions.

1. You'll need to get a copy of the dotenv (.env) file from someone at GoodPractice see the current stack-demo README.md for details.
2. Create the following directory structure cd root mkdir stack-pack
3. cd stack-pack and git clone the following from the gp-technical repositories, 
 * stack-pack-api
 * stack-pack-app
 * stack- pack-aws
 * stack-pack-components
 * stack-pack-dev
 * stack-pack-file
 * stack-pack-gpapi
 * stack-pack-mongo
 * stack-pack-request
 * stack-pack-util

4. You should have cloned 10 repositories into the stack-pack directory
5. You will need to run a swap.js file in order to edit package.json file to point dependencies to local files not the npm 
   modules. This is done before an npm install step.
6. cd stack-pack-dev and run npm link
7. cd stack-pack/stack-pack-api
8. Run node swap.js local
9. In the following order run npm install in the root of each directory 
   * stack-pack-mongo, 
   * stack-pack-dev,  
   * stack- pack-components, 
   * stack-pack-request, 
   * stack-pack-util, 
   * stack-pack-aws, 
   * stack-pack-file, 
   * stack-pack-gpapi,
   * stack-pack-api, 
   * stack-pack-app
10. Clone stack-demo into the root of your folder structure
11. cd stack-pack/stack-pack-dev/src and  run node swap.js local
12. Before running npm install in stack-demo/api and stack-demo/app, remove the package-lock.json files in those directories (rm package-lock.json) and run npm install
13. Copy the .env file provided into stack-demo/api
14. You should be able to run npm start in stack-demo/api and stack-demo/app to start the app

Note:
You may get an error thrown when running npm start in stack-demo/api . Just run npm start again and the app should start.








