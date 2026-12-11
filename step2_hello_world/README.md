# Writing a Hello World program in Python

## Introduction

When we write source code, we use a text editor.

The text editor could be a graphical program (like TextEdit) or a command-line program (like vim).

In this tutorial, we'll use TextEdit, because it's easier to learn than vim.

But in the future, we'll use both, because it helps to know both TextEdit and vim.

## What if I'm using Windows?

I'm using a MacBook, but a lot of people use MS Windows - both operating systems are great for coding.

(Linux is too, for that matter.)

If you're using MS Windows, then you can use Notepad as your text editor.

TextEdit and Notepad are very similar. They are both lightweight text editors.

## How do I open TextEdit?

If you're using a MacBook, you can move your mouse to the bottom of the screen, so that your Dock appears.

Then, you can click on the Finder icon, which is in the left corner of your Dock.

After that, you can click on Applications.

Within the Applications folder, you can double click on TextEdit.

The TextEdit UI might change across different versions of macOS.

At the moment, it shows a Finder-like window, with a button at the bottom that says "New Document".

After I click on New Document, I see a text editor appear, and at the top it says "Untitled".

Currently, it's in Rich Text mode. We need to switch to Plain Text mode.

The menu bar at the top of my screen has the following menus (from left-to-right):
1. Apple logo
2. TextEdit menu
3. File menu
4. Edit menu
5. Format menu
6. View menu
7. Window menu
8. Help menu

If you click on the Format menu, you'll see an option that says "Make Plain Text".

When I click on this option, it changes the appearance of the text editor, to accomodate plain text.

Now we can proceed with writing our source code.

## Creating a Code directory to store our code

We want to save our source code in a directory that's easy to remember.

One option is to create a folder called Code in our user directory.

We can do this in Terminal.

Let's move our mouse to the bottom of the screen, so that the Dock appears.

Then, click on Finder, in the left corner of the Dock.

Then, go to Applications, Utilities, and double click on Terminal.

Then, type the following commands in Terminal:

    % mkdir ~/Code
    % ls

The first command, mkdir, creates the Code folder.

The second command, ls, prints a listing of our user directory.

You should see a folder called Code appear in the listing.

We'll save our source file in this folder.

## Writing a program in TextEdit

Just to confirm, we are looking at a TextEdit window that's in Plain Text mode.

You might see a blinking cursor that shows where the next character of text will be inserted.

(The mouse is often called a mouse, a pointer, a cursor, or a hand, depending on the icon that you see.)

Now, with the window in focus, type the following into TextEdit:

    print("hello world")

That's our program - a single print statement.

After doing so, move your mouse to the top of the screen, and click on the File menu.

(The menu bar should look like this: Apple logo, TextEdit, File, Edit, Format, View, Window, Help.)

After clicking on the File menu, click on Save, which should be listed in the dropdown.

This should cause a dialog window to open, which lets you input the file name, the location, the encoding, etc.

First we will choose a location for saving.

The location dropdown is indicated by a folder icon.

If the location dropdown is collapsed, you can expand it by clicking on the downward facing arrow.

This should open a Finder-like user interface.

You can use it to find the Code folder that we created.

On my MacBook, my user directory is listed in the favorites, on the left hand side.

I click on my user directory, then I scroll down to the Code folder, and select it, so that it's highlighted in blue.

In the text field at the top labelled "Save As", we'll input the filename: helloworld.py.

Plain Text Encoding (at the bottom of the dialog) should be set to Unicode (UTF-8), which is the default for macOS.

Then click on the Save button, in the bottom right of the dialog, which should be highlighted in blue.

## Running the program

Now let's open Terminal.

We move our mouse to the bottom of the screen, so that the Dock appears.

We click on Finder in the left corner of the Dock.

We go to Applications, Utilities, and double click on Terminal.

When the Terminal window comes into focus, we type the following commands into Terminal:

    % cd ~/Code
    % ls
    helloworld.py

You can see that our file shows up in the Code folder, because we saved it into this folder using TextEdit.

Now it's time to run our program.

We can run the program by typing the following command in Terminal:

    % python3 helloworld.py
    hello world

Voilà. It worked.

We wrote our first Python program, helloworld.py.

We were able to run it in Terminal.

The Python interpeter executed our Python code, and output the text "hello world" to standard output.
