# Purpose
There are three development environments Source, Develop, and Production.

## Source
Source is for developing locally on your host computer or on a Docker container hosted on your computer.   It is exactly the same as develop environment.  However, we intend to use source with the built-in angular-cli `ng-serve` command.  What `ng-serve` does is starts up a [Webpack Dev Server](https://webpack.github.io/docs/webpack-dev-server.html) which is a webpack middleware that starts up a small node express server.  It has automated refresh built in (live reload) so development can be quick and automatic when you save your file.  It bundles up your application and creates a "distribution" folder in memory.  It is designed to quickly build your application frequently.  The source environment is great for your local development. 

## Develop
Develop is the next environment.  We intend to use it to build what Elephant Ventures calls the "Integration" environment.  That means it is intended to connect this application with an external API servers.   We intend to put this build on the Cloud so other developers can interact with the application.  Debug statements are turned on.  The files it generates are not minified or uglified.  We plan to use the Github develop branch to represent the develop environment.

## Production
Production is the last environment.  We intend to use it to build an optimized application.  This application is connected to other API servers. We intend to put this build on the Cloud for developers and stakeholders (Non-Techies) to interact with the application. Somethings to note,  debugs are turned off.  The file it generates are minified and uglified.  We plan to use the Github master branch to represent the production environment.