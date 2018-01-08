```javascript
"scripts": {
  "dev": "webpack-dev-server --progress --colors --inline --hot",
  "build": "webpack --progress -p"
},
```

 #### Development

  *"dev": "webpack-dev-server --progress --colors --inline --hot"*
  
  Builds the development server [webpack-dev-server](https://webpack.js.org/configuration/dev-server/)
   
  **Options:**
  
 * *--progress: Output running progress to console.*
  
 * *--colors: Enables/Disables colors on the console.*
  
*  *--inline: Toggle between the dev-server's two different modes. By default the application will be served with inline mode enabled. This means that a script will be inserted in your bundle to take care of live reloading, and build messages will appear in the browser console.*
            
* *--hot: Hot Module Replacement (HMR) exchanges, adds, or removes modules while an application is running, without a full reload.
        More information at [HMR](https://webpack.js.org/concepts/hot-module-replacement/)*

#### Production

  *"build": "webpack --progress -p"*
  
  Builds webpack modules, that are mapped under *[webpack.config.js](webpack.config.js)*
  
  **IMPORTANT!!**
  
   If you did build and want to move to development again, remeber to delete all contents of the public folder! Otherwise changes won't be compiled
 
  **Options:**
  
  * *--progress: Output running progress to console.*
  