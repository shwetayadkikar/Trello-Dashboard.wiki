There are two reasons why I chose visual studio for developing my angular project

1. I am an ASP .NET MVC developer. Naturally, I love visual studio. So I wanted to use visual studio for my angular     Js project. It does not provide great intellisense for angular as many other editors do but as my main objective was to learn angular, it actually was better this way.
2. Git extension in visual studio 2013. Since I am well aware of TFS, learning git via similar interface was easier.

### Steps for creating the project
1. Create an empty ASP .NET web application project.
2. Install Angular Nuget package. It will create a script folder in your project. (If you don't see it in your folder, click on show all files button at the top of solution explorer and then include the folder in the project by right clicking on it )
3. Add folder for your angular app's scripts.
4. Add Index.html file which will be the main view.
5. Create your app's folder structure inside the main folder (described in in next chapter)
6. Run the app, browse to http://localhost:your_port/your_app_name. This should load your app.

### Using Visual studio's git extension

1. Install Nuget package for git
2. Right click on the solution and select "Add solution to source control"
3. Select Git in the prompted box.
4. Create an empty Repository on github.com
5. Go in Team Explorer in visual studio, click on unsynced commits. Give the URL of your Git Repo and publish your     changes to the remote repository. (if you wish, you can commit your changes locally first and then publish them together later on remote repo)
6. You can create branches to do minor commits, or to maintain your releases. (if you want to release some enhancement in later release but you want to work on those items now, you can commit such changes in  temp branch)
7. In Team Explorer, if you click branches, you can see the merge option. You can merge code from one branch to the other and commit locally. Later publish it when needed.





