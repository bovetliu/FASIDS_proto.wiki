# Deploying FASIDS_proto
#### 1.Deploying locally on windows 10 for development purpose.
  1. Making sure NODE.JS is installed on this computer
  2. Making sure MongoDB is installed on this computer and its service is launched. 
    * if not, running MongoDB service locally just by typing: 
      `mongod.exe --dbpath "D:\webdesign\mongoData"` 
    * The path (`D:\webdesign\mongoData`) apeared above can be any path you like or that make sense to you 
  3. If you newly cloned this project into your computer, then please `npm install` at the root directory where you put the project.
  4. Making sure nodedev package is GLOBALLY installed on your computer. If not, please refer [nodedev npm directory][1] to install it
  5. Using windows commoand line tools or double click the `start_app.bat` to run the application (`start_app.bat` is not tracked by git due to security issues)  

#### 2.Deploying locally on Ubuntu 14.04 for development purpose.
  1. step 1 and step 4 are the same with descriptions in windows section for deployment
  5. Using bash to execute `start_app.sh`, to run application   

#### 3.Deploying on one TAMU university server using IISNODE and IIS.  

[1]: https://www.npmjs.com/package/nodedev