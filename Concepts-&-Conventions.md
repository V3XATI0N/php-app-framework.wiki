The idea with this project is to create a platform suitable for relatively quickly developing usable web apps to do basically whatever. It's supposed to be modular and fairly straightforward, but to accomplish that, some of the standard concepts have been abstracted in weird ways.

# Oh no, it's PHP

It's true, PHP sucks. Oh well, it is what it is. The good news is we don't have to look at those ugly and highly embarrassing ".php" file extensions in the URL, so you can pretend you're using a real language. The bad news is that this requires the `index.html` file to handle _literally_ everything, and the code on other pages to receive whatever data the index gives them. Essentially everything you see from regular pages to CSS to JavaScript, is added to the data stream by `include()`. There are some benefits to this, like you can put PHP code in your JavaScript or CSS files to do things dynamically. Just be warned that Real Developers™ will laugh at you.

# Data Objects

Since the core of any application is essentially the management of data objects, this framework provides a more or less sane way to define object models and interact with object instances.

# API

Everyone likes REST APIs, right? Good. We provide conventions for building them out pretty easily. There's documentation in the /api folder, read that until this wiki is more useful.

# Plugins

If you want to actually _do_ anything, you'll have to install or create a plugin for that purpose. Top Secret plugins exist for a lot of things (even my stupid webcomic site uses this framework) but the only ones published so far are for managing Salt minions. That is sad, you should make some different plugins.