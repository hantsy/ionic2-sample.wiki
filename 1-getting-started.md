#Getting Started with Ionic 2


Ionic 2 is based on Angular 2, and provides TypeScript and ES 6 support.

## Prerequisite

Before create an ionic2 project, you have install related package via `npm`. I assume you have installed NodeJS and have some experience of NodeJS ecosystem.

    npm install -g ionic@beta cordova
	
Currently, ionic 2 is still under active development, please read the [ionic 2 roadmap](https://docs.google.com/document/d/1Qlc5X2eJyOB0izkFlH7KJ5BmMi0MeXUZRHJHt3hS6Wo/edit) for more defails.

## Create project skeleton

Use `ionic start` command to create a new ionic project.

    ionic start ionic2-sample blank --v2 --ts 
   
This command will create a new folder named **ionic2-sample** for this project.

**blank** is the ionic project template we used in this project. There are several official templates provided by ionic:

* **blank** is the simplest template, just an empty project with a simple home page.
* **tabs** will add a tab based pages into the source codes.
* **sidemenu** will create a sidemnu by default.
* **tutorial** will generate some sample pages same as [the official getting started tutorial](http://ionicframework.com/docs/v2/getting-started/tutorial/).

`ionic` is compatible with ionic 1, it is magic. **--v2** tells ionic command to create a project for versoin 2.

**--ts** tells ionic command to use TypeScript as default language.

After the command is completed, enter the new created **ionic2-sample** folder.

    cd ionic2-sample

The project constructure is similar with the following:

    +--app 
	+--hooks
	+--node_modules
	+--plugins
	+--resources
	+--typings
	+--www
	---config.xml
	---gulpfile.js
	---package.js
	---tsconfig.js
	---typings.js
	
* **app** is the source folder we will add codes.
* **hooks** place some scripts and applied in the ionic build lifecycle.
* **node_modules** is the npm package install folder.
* **resources** includes some ionic resources for project, such as app icon and splash picture etc.
* **typings** is the folder of TypeScript definition files.
* **www** includes the **index.html** and final build results.
* **config.xml** is the ionic config file.
* **gulpfile.js** is the Gulp build config file.
* **tsconfig.js** and **typings.js** is config file for TypeScript.
* **package.js** is the npm config file.

## Run 

Run the project in web browser. By now, we have not added device related plugin into this project, you can preview and play it in browser directly.

    ionic serve
	
Open your favorite browser and navigate to [http://localhost:8100](http://localhost:8100).

![ionic 2 view in Chrome](https://github.com/hantsy/ionic2-sample/wiki/ionic2-view-browser.png) 

You can also run this project in real devices. Run on Android device.

	ionic run android

This command will add android platform essential codes to prepare the Android build environment. Then build the project and package it into a apk file and install it into Android devices. 

**Make sure you are running an Android device and it is connected to your system**.	
	
Similarly, run on IOS device.

    ionic run ios
   
ionic also provides a series of official tools to help you build apps effectively, such as Labs, Creator, View, and online ionic.io platform. Go to [ionic.io](http://ionic.io) for more details.

Read the online [CLI docs](http://ionicframework.com/docs/v2/cli/) to get full description of `ionic` command line.	
	
    