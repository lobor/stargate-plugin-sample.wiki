# Front API
The point of entry of Webpack bundle is `[directoryPlugin]/front/index.jsx`.
Routes and navigation are loaded and added on App stargate by 2 functions => `setRoutes` and `setNavigation`.
When you plugin is uninstalling, stargate's app launch an event for delete routes and navigation
`window.addEventListener(conf.name + ':delete', function (e) {
  deleteRoutes(Routes);
  deleteNavigation(Navigation);
}, false);`