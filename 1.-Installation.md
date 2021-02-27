1. Clone the repository using `git clone https://github.com/uwigem/wiki2019.git`
2. Install the version of node used in this project. This process is 'better' on a Mac/Linux machine.
  * If you want to have multiple versions of Nodejs on your computer, use NVM which the instructions below show. If not, then manually download and install the version of node within the `.nvmrc` file.
  * NVM instructions for mac:
    * Uninstall NodeJS/NPM from your computer using instructions from this page: https://stackoverflow.com/questions/11177954/how-do-i-completely-uninstall-node-js-and-reinstall-from-beginning-mac-os-x
    * Install NVM using instructions on this page: https://github.com/nvm-sh/nvm
  * NVM instructions for windows: 
    * Definitely possible, but different. I believe [this](https://github.com/coreybutler/nvm-windows) should work. I used it before. 
  * `nvm` is a node version manager, which allows you to manage several different versions of node on your computer at once. Your coursework may require a different version of node. This application does as well. In my previous internship, there were many different versions of node used and this is how they managed it.
3. Make sure to `nvm use` when your current working directory is the repository. It will read the `.nvmrc` file and switch to that version of node (if it isn't set as the default).
  * You should just set it as the default, you will likely not be working on any other projects that will require a different version of node.
4. Install packages using `npm install`
5. `npm start` to start the application, and `npm run build` to build the application.

**NOTE** you will have to use `nvm use` every single time you open the folder's working directory in your terminal window if your default is not the correct node version.