This guide should get you up and running with everything you need to work on the front-end of the app.

## 1. Installing Node.js
The front-end development workflow we have set up on this project, like most modern workflows, depends on Node.js. Node.js is a version of JavaScript that runs on your computer or on a server instead of in a browser. A lot of tools for front-end development are written with Node.js, since the people writing them are often front-end developers who are used to JavaScript.

On macOS / Linux I recommend installing Node.js through `nvm`, since this makes it really easy to control which version of Node you’re using across multiple projects. Follow their [installation instructions](https://github.com/nvm-sh/nvm#installing-and-updating), then do “`nvm install 14`” in your terminal.

If you’re using Windows, it might be worth installing Microsoft’s [WSL](https://docs.microsoft.com/en-us/windows/wsl/about). This will give you an environment to work in that works the same way as a macOS / Linux environment with the same commands and functionality. If you can get WSL set up, you can follow the instructions above. If not, try using `nvm-windows`, following steps 1–6 [here](https://docs.microsoft.com/en-us/windows/nodejs/setup-on-windows#install-nvm-windows-nodejs-and-npm). If you can’t get that to work, you can install the “Current” release from https://nodejs.org/.

In either case, after you’re done with these steps, you should be able to type `node -v` in your terminal, and see that you have Node 14.3.1 installed:
```sh
❯ node -v
v14.13.1
```

## 2. Installing project dependencies
After you’ve cloned our project repository, navigate into the `client` directory in your terminal using `cd`. Listing the files in this directory using `ls`, you should see one called `package.json`. This is a standard file in Node.js projects which, among other things, outlines what all the project’s dependencies are - all of the tools and pieces of JavaScript code that you’ll need in order to work on the front-end. Once you’re in the same directory as `package.json`, you can run `npm install` to grab everything!

## 3. Starting the project
After `npm install` completes, just use `npm run dev` to start the development environment. You should see a message that looks like:
```
ready - started server on http://localhost:3000
event - compiled successfully
```
Now, if you open http://localhost:3000 in your browser, you should see the site! Right now, this just looks like the message “Hello, world!,” but we’re going to start expanding this soon!