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

Let's assume, for the sake of this tutorial, that we want to install version 3.r.s, and that it's not already installed.

The variables r and s stand for numbers.

For example, 3.r.s could stand for 3.10.1.

We can install a version of Python by visiting the official website: [https://www.python.org/](https://www.python.org/).

Then, you can hover your mouse over the Downloads tab. A dropdown should appear, with "All releases", "Source code", "Windows", "macOS", "Android", "iOS", "Other Platforms", "License", and "Alternative Implementations" as options.

If you're using macOS, like me, you can click on macOS.

This should open a page with the header text "Python Releases for macOS".

You can read through the list of Stable Releases and choose whichever release you want. That is, you can choose whichever version you want.

For example, you can choose Python version 3.10.1, which was released on December 6, 2021.

If you opt for version 3.10.1, then 3.r.s would stand for 3.10.1 (the variable r would stand for 10 and the variable s would stand for 1).

You might ask, "Why do you go to the trouble of using variables?"

It's for a couple reasons.

First, I don't want to share what versions of Python I use.

That information is a little private.

Second, I don't want to bias my reader by recommending a specific version.

You might ask, "What goes through your head when you choose a version?"

This is a good question.

I actually think about which version is most secure, and which version has the features that I want or need.

Anyway, back to the main subject.

We can read through the list of Stable Releases, and choose a stable release. After we choose a release, we can click on the macOS installer link, in the bullet point that says "Download macOS installer".

This should cause a .pkg file to appear in our Downloads folder.

We can click on the .pkg file in our Downloads folder.

It causes the Installer app to appear on our screen, with the window title "Install Python", the text "Welcome to the Python Installer", and a button which says "Continue".

We can proceed through the series of prompts until we reach the last prompt, which has a button that says "Install".

Then we can click on the "Install" button.

When it prompts us for our password, we can enter our password or use Touch ID to authenticate. (It might require an administrator account.)

After it has finished installing, it opens a folder called Python 3.10. (Bear in mind that we are using Python 3.10.1 as an example.)

Ok, so far so good.

If all went well, Python was installed onto our system.

Now, let's verify that it got installed.

## Verify that Python got installed

To verify that Python got installed, we can open a new Terminal window.

We can click on Finder in the bottom left of our Dock, go to Applications, Utilities, and then click on the Terminal icon.

This should cause a new Terminal window to appear on our screen.

Then we can type the following command in Terminal:

    % python3 --version
    Python 3.10.1

You can see that we installed version 3.10.1 of Python.

(Before, I used the variables r and s, but now I'm using a specific version as an example.)

We can also inspect our ~./zprofile file, which was updated by the installer.

Here are the contents of my ~./zprofile file.

    % cat ~/.zprofile
    # Creating aliases for python3 and pip3
    alias python="python3"
    alias pip="pip3"
    # Setting PATH for Python 3.10
    # The original version is saved in .zprofile.pysave
    PATH="/Library/Frameworks/Python.framework/Versions/3.10/bin:${PATH}"
    export PATH

The ~./zprofile file is a configuration file for zshell (abbreviated zsh).

In the first three lines, I create aliases for python3 and pip3.

In the next four lines, I add Python version 3.10.1 to my PATH variable.

When we run a command in Terminal, it searches our PATH variable for a folder that contains the command as a program. If it finds one, then it runs the program in that folder. It does this after it finds a match, and it only does this once (it stops after the first match).

This is what happens when we run the command "python3" in Terminal.

It searches our PATH variable for a directory that contains python3, and it discovers that the directory "/Library/Frameworks/Python.framework/Versions/3.10/bin" contains the desired program.

Then, it runs the program inside this folder.

You can even try running it directly, by qualifying the full path.

    % /Library/Frameworks/Python.framework/Versions/3.10/bin/python3 --version
    Python 3.10.1

It's a lot easier to type python3. But I wanted to show how it works.

Ok, I think we're done.

We verified that version 3.10.1 of Python was installed.

But remember, this process works for any version.

Initially, I used the variables r and s to indicate that we can use this process to download any version of Python.
