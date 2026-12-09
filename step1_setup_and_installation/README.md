# Setup and installation

## Introduction

Installing a program means downloading it and storing it on your hard drive.

Setup is a bit different...

Setup is all of the work that goes into making it ready for use.

In this readme file (the first step of our step-by-step tutorial), we can talk about how to install Python, and how to make it ready for use.

## See what versions of Python are already installed

It helps to point out that I'm using a MacBook Pro.

If I click on the Apple logo in the upper left corner of my menu bar, and then click on About This Mac, it shows what operating system and chip I'm using.

Then I can click on the Finder icon, in the bottom left corner of my Dock, go to Applications, Utilities, and click on Terminal.

It opens a Terminal window, and puts it in focus.

I type the following commands in Terminal:

    % python3 --version
    Python 3.x.y

    # I chose to hide my version number and call it 3.x.y

    # Now let's see what other versions I have installed
    % ls /Library/Frameworks/Python.framework/Versions
    3.t	3.u	3.v	3.w	3.x	Current

    # Once again, I chose to hide my version numbers, and call them 3.t, 3.u, 3.v, 3.w, and 3.x

    # You can see that I have five different versions installed
    # The current version is 3.x.y, as indicated by the command "python3 --version"

    # If you type the command "ls -als /Library/Frameworks/Python.framework/Versions/Current/bin"
    # you'll find that python3 is an alias that maps to a specific version, python3.x.y

Ok, this part is done.

We confirmed that versions 3.t, 3.u, 3.v, 3.w, and 3.x are already installed.

The current version, which is aliased by python3, is version 3.x.y.

Let's assume, for the sake of this tutorial, that we want to install version 3.r.s.

## What if Python is not already installed?

I already have Python installed on my MacBook, as you can see above.

But what if it's not already installed?

I can simulate an environment where it's not already installed, by setting my PATH variable to an empty value.

I can do this by typing the following commands in Terminal.

    % python3 --version
    Python 3.x.y
    % export PATH=""
    % python3 --version
    zsh: command not found: python3

If you get an error message like this, then it might mean that Python is not installed on your system, in which case we can install it.

## Installing version 3.r.s of Python

Work in progress
