For begining fork [stargate-plugin-sample](https://github.com/lobor/stargate-plugin-sample), change name of repository by `stargate-XXXX` where `XXXX` is the plugin's name.

Then, you should clone [Stargate](https://github.com/lobor/stargate)
`git clone https://github.com/lobor/stargate`

Go to plugins directory
`cd ./stargates/plugins`

And clone your project
`git clone https://github.com/[USERNAME]/stargate-XXXX`


Now, you should change path in your project
  - in package.json change `sample-plugin` by `stargate-XXXX`
  - in webpack.config.js change `pluginsample` by `XXXX`
  - in index.js change `PluginSample` by `XXXX`


