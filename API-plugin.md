- [Plugin class](#plugin-class)
- [Front API](#front-api)
- [Back API](#back-api)

# Plugin class
The point of entry is `[name of your package]/index.js`  
When stargate start, or install a plugin, this file is call and load back and front.  
This file allows you to interact with stargate back. It's a extend class of Plugin

```javascript
import { Plugin } from './../../core/';

class PluginSample extends Plugin {
  get props() {
    return {
      dependencies: [], // dependencies of your plugin
      conf: require('./config/config')
    };
  }

  // launch when config file has been changed
  onConfig(){
  }

  // launch when depencies has been load
  onDependencies(){

  }

  // launch when back has been load
  onBack(){

  }

  // launch when front has been load
  onFront(){

  }
}
export default PluginSample;
```

```javascript
// plugin class
class Plugin {

  // load back
  loadBack() {
    
  }

  // set the config file
  setConfig(conf){
    
  }

  // set dependencies
  setDependencies(deps){

  }

  // load front
  loadFront() {
  
  }
}
export default PluginSample;
```

# Front API
The point of entry of Webpack bundle is `[directoryPlugin]/front/index.jsx`.  
Stargate's app create 3 globals variables for develop you plugin:
  - React => window.React
  - material-ui => window.Ui
  - material-ui-colors => window.Colors

## Routes and Navigation
Routes and navigation are loaded and added on stargate's app by 2 functions => `setRoutes` and `setNavigation`.

When you plugin is uninstalling, stargate's app launch an event for delete routes and navigation  
```javascript
window.addEventListener(conf.name + ':delete', function (e) {    
  deleteRoutes(Routes);    
  deleteNavigation(Navigation);    
}, false);
```
`Routes` and `Navigation` are json files
```javascript
// navigation.js

module.exports = [
	{
		"label": "Sample menu", // text showing on menu
		"href": "/sample/url", // url
		"icon": "menu" // icon
	}
];
```
```javascript
// routes.js

// import components of React
import SampleViews from './../views/sample/Sample.jsx';

module.exports = [
	{
		pattern: '/sample/url', // url to match
		component: SampleViews, // component associated to url
		name: 'sample_name' // name of route
	}
]
```

## Components
In views you have the differents pages of your plugin. It's simple React's component
```javascript
class Sample extends React.Component{
  render(){
    return (
      <div>
        Sample views
      </div>
    );
  }
}

export default Sample;
```

If you want add style on your components, create file `style.js` on your views directory
```javascript
module.exports.styleGlobalDiv = {
  marginTop: '30px'
};
```
Import this file and apply on your element
```javascript
import { styleGlobalDiv } from './style.js';
class Sample extends React.Component{
  render(){
    return (
      <div style={styleGlobalDiv}>
        Sample views
      </div>
    );
  }
}

export default Sample;
```

## Compile your js file in assets
For compile your js file, got to root directory of stargate and launch for watching file  
`npm run watch:js plugins/[name of your plugin]/webpack.config.js`  
or for build  
`npm run build:js plugins/[name of your plugin]/webpack.config.js`  

## Context of components
It exists 2 context for your components
 - socket io
 - authentification

you call this in your component by:
```javascript
class Sample extends React.Component{
  [...]
}

Sample.contextTypes = {
  auth: React.PropTypes.func,
  io: React.PropTypes.object
};

export default Sample;
```

### io
```javascript
// run a emit of socket io
this.context.io.run('sample:get', {test: 'test'}, (dataReturn) => {
  
});

// run a on of socket io
this.context.io.on('sample:onChange', (dataReturn) => {
  
});

// run a off of socket io
this.context.io.off('sample:onChange');
```

### auth
```javascript
this.context.auth() // output: true or false
this.context.auth(data) // output: set auth and return data value
```

# Back API
The back is routes of express and socket, the entry point is `back/index.js`  
A file load the differents routes `back/routes/load.js`

```javascript
module.exports = {

  // routes for sockect io
  api: [
    require('./api/sampleApi'),
  ],

  // routes for express
  front: [
    require('./front/sampleFront'),
  ]
};

```

## Socket's routes
```javascript
export default [
  {
    'name': 'sample:test', // name of you call of socker
    'dep': [] // dependencies you need, ex: server, other plugin, socket, etc...

    /**
     * params:
     *   - data => element send by socket 
     *   - fc => callback function 
     */
    'call': function(data, fc){
        fc(data);
    }
  }
];
```

## Express's routes
```javascript
export default [
  {
    'url': '/sample/front', // url for access to this route
    'type': 'get', // method of your call (POST, GET, PUT, DELETE)
    'dep': [], // dependencies you need, ex: server, other plugin, socket, etc...

    /**
     * params:
     *   - req => request of express 
     *   - res => response of express 
     */
    'call': function(req, res){
        res.write('sample');
    }
  }
];

```