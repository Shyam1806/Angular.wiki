Welcome to the Angular wiki!


While Setting up new project. We get some error messasges from command prompt like this. The Error Msg Picture was submitted below

Solution for the error is 

Steps for Clearing the error:
npm uninstall -g @angular/cli

npm cache clean --force

npm install -g @angular/cli[enter image description here][1]

After that open the destination of the project using Cd in command line

Now We Create the Project Like These

ng new [Your app name]

for Ex:

ng new MyfirstProject

After Creating project uYou want to run in browser just command 

ng serve [This command is used to run the angular project in the browser]