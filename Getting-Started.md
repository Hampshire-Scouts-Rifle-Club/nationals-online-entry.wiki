This system is built on React and javascript, and that's the main thing to get familiar with. Under the hood Node is running the site, but all you really need to know about that is how to start it running. Amazon Web Services hosts this on the cloud, but we can run it on our own computers as well. We use other AWS technologies for parts of the system, like the database, but we can leave those until you need to know them. As you've probably guessed the source code is saved here on GitHub.

I've been bringing Jenna Culshaw up to speed to contribute. Jenna has done her computing GCSE and is going on to do it at A-Level. So far we've got to grips with React and javascript, and installed the tools on her laptop. The next thing we're going to do before launching in the scout nationals system is learn about modern React using Hooks, and how and why we use typescript in preference to plain javascript.

# Getting to know React and javascript

React was invented by facebook a few years ago and is taking over the software development world. It makes modern web applications easier to develop, faster, and less likely to have bugs. 

It has been so popular that it has started to take over app development on mobile phones as well, this version is called React Native. It works so well that Apple has got on board, and last year released Swift UI as their new preferred way to do user interfaces on iOS. Swift UI isn't exactly React, but is all the same principles.

A great way to learn React, and start to pick up some javascript, is to do the [tutorial on the React website](https://reactjs.org/tutorial/tutorial.html) where you build a Tic Tac Toe game. It is very clear and teaches some important software engineering principles.

## Installing the tools

Doing the tutorial is a great point to get the tools installed on your computer. You'll need to install node.js, which you can [download and install from their website](https://nodejs.org/en/). Visual Studio Code is a great editor, and what I use for working on this project. You can [download it for free from Microsoft](https://code.visualstudio.com).

When you go through the [Tic Tac Toe tutorial](https://reactjs.org/tutorial/tutorial.html) choose the option for using a local development environment. Getting it working for that is the same as getting it working for the scout nationals.

# Moving to modern React and typescript

Typescript is javascript, but better. It allows you to use the latest javascript and will still work on old browsers. It adds the ability use types and makes the tool support a lot better. When we use typescript our tools can suggest completions better, and highlight errors before we run the code. That's why we use typescript on this project.

React is great, but since it was released in 2015 they found some things could be better. There were pain points that came about from using classes that extended React.Component, so now they recommend we don't and that we should use a feature called hooks for implementing state. 

If you take React tutorial until you have it working, but not yet added the optional time travel feature, then follow along as I describe the simple changes to convert it to using modern React and typescript. As you'll find in the scout nationals code base.


