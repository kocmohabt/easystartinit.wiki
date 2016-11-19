# Start project with Gulp

Before you start configuring Gulp project, make sure that you have node.js installed on your computer. Check [How to install Node.js](https://github.com/kocmohabt/easystartinit/wiki/How-to-install-Node.js)

If already have node.js we can start configuring our project.

1. Create project folder (for example `/gulp-project`)
2. Open the `/gulp-project` folder and [run cmd from this folder](/). 
3. Type `npm init` and run this command. Answer on the questions in cmd right as this command will finish, in you folder you'll see the `package.json` file. This config file will hold all our project dependencies.
4. Now we have install Gulp plugin globally (if we didn't do it earlier).

    Run next command.
    ```
    npm install gulp -g
    ```
5. After that we have to install gulp locally for out specific project
    
    Run next command.
    ```
    npm install gulp --save-dev
    ```