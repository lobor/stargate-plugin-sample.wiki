# Files structure

```
stargate-plugin-sample
│   .gitignore
│   package.json
│   webpack.config.js
│   index.js
│
└───config
|   |   config.js
|
└───front
│   │   index.js
│   │
│   └───assets
|   |   │   pluginsample.js
│   |
│   └───src
│       │   index.jsx
│       |
|       └───routes
|       |   │   navigation.js
|       |   │   routes.js
│       |
|       └───views
│           |
|           └───sample
|               |   Sample.jsx
|               |   style.js
│   
└───back
    │   index.js
    │
    └───routes
        │   load.js
        |
        └───api
        │   |   sampleApi.js
        |
        └───front
            |   sampleFront.js
```

## Config directory
In config, you put your configuration you need, it can be constants, paths, ... 

## Front directory
All files on the front are in this folder. The views, components, routes, assets of your plugin.

You can found sub-directories assets and src. 
- Assets in there all the static files you need, the js file bundle by webpack, font, images or other.
- Src are files for develop your interface. More specificaly, in views the render page, and routes your menu navigation and your routes (url matching)

## Back directory
All files on the back are in this folder. Your define the Socket api route in back/routes/api and for render by express js in back/routes/front.

When a route is adding, you should add the path on load.js in the good category, api or front.
