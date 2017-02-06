Here a few tips and tools I use to debug

## Augury
One of the most useful tool to debug in Angular 2 is Augury.  You can find it here https://augury.angular.io/ .   All you literally have to do is download Chrome extension.  To use it, Open up your console menu and click on the Augury Tab.  The left is a component tree and the Right is the state. One of the cool things about this tool, to you can actively see the set state and interact with it dynamically.

## Chrome Debugger
If you want to step through the code, I recommend using the chrome debugger. With Angular CLI.  All you need to do start the application, navigate to the source file, and find the component you want to test. 

## Debugger bombs
If you add debugger; statements in the typescript the code.  When the browser encounters the debug statement, it will pause the application.

## Console.log
Use console.logs() add a single line to the code and it will print out the results on the browser screen.



 
