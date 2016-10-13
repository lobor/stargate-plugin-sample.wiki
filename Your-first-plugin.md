For begining fork [stargate-plugin-sample](https://github.com/lobor/stargate-plugin-sample), change name of repository by `stargate-XXXX` where `XXXX` is the plugin's name.

Then, you should clone [Stargate](https://github.com/lobor/stargate)  
`git clone https://github.com/lobor/stargate`

Go to stargate directory and nstall dependencies of stargate  
`cd stargate && npm install`

Go to plugins directory  
`cd ./stargates/plugins`

And clone your project
`git clone https://github.com/[USERNAME]/stargate-XXXX`


Now, you should change path in your project
  - in package.json change `sample-plugin` by `stargate-XXXX`
  - in config/config.js change `pluginsample` by `XXXX`
  - in front/assets change file's name `pluginsample.js` by `XXXX.js`

Go to root directory of stargate, launch `npm install && npm start` and got to http://loclahost:7070

If you need npm packages for you plugin, you could add package on package.json of your plugin, and launch  
`npm install`  

Also, a file install.js exists, if you want launch a script after dependencies's install

