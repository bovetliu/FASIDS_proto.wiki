# Deploying FASIDS_proto
#### 1.Deploying locally on windows 10 for development purpose.
  1. Making sure NODE.JS is installed on this computer  
  ![alt text][deploying_01_nodejs_installed.JPG]
  2. Making sure MongoDB is installed on this computer and its service is launched. 
    * if not, running MongoDB service locally just by typing in a new command prompt window: 
      `mongod.exe --dbpath "D:\webdesign\mongoData"` 
    * The path (`D:\webdesign\mongoData`) apeared above can be any path you like or that make sense to you, the purpose of the path designated by "--dbpath" is to specify a path to put mongo local journal files.   
  ![alt text][deploying_02_mongoDB_started.JPG]
  3. If you newly cloned this project into your computer, then please `npm install` at the root directory where you put the project.
  ![alt text][deploying_03_npminstall.JPG]
  4. Making sure node-dev package is GLOBALLY installed on your computer. If not, please refer [node-dev npm directory][1] to install it
  5. Using windows commoand line tools or double click the `start_app.bat` to run the application (`start_app.bat` is not tracked by git due to security issues)  
  ![alt text][deploying_05_running_application.JPG]

#### 2.Deploying locally on Ubuntu 14.04 for development purpose.
  1. step 1 and step 4 are the same with descriptions in windows section for deployment
  5. Using bash to execute `start_app.sh`, to run application   

#### 3.Deploying on one TAMU university server using IISNODE and IIS.  

[1]: https://www.npmjs.com/package/node-dev


[deploying_01_nodejs_installed.JPG]: ./images/deploying_01_nodejs_installed.JPG "making sure NODE.JS is installed"
[deploying_02_mongoDB_started.JPG]: ./images/deploying_02_mongoDB_started.JPG "making sure MongoDB service is on"
[deploying_03_npminstall.JPG]: ./images/deploying_03_npminstall.JPG "run npm install"
[deploying_05_running_application.JPG]: ./images/deploying_05_running_application.JPG "run application"