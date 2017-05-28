This is the starting page for the wiki, and will deal with setup. Each page will begin with a short blurb about the goal of the page and the "target audience". This specific page will deal with the setup to allow you to download, execute and begin learning from this Project. 

This page has been written at the "technical manager" level, with the assumptions that they 
1) "know what Github is"
2) "know what code is"

The assumption is also that they do not have
1) "a copy of Github Desktop"
2) "an updated version of ruby"
4) "know how to open their local Terminal in their MacBook and install / execute command-line software"
5) "an understanding of basic Linux functions / how to navigate folders"

If the previous does not sound like you, maybe you should advance to the next page labeled "Installing the Tools"

Care will be taken to provide "plain English" documentation, but without using excessive "nerd English".

# Installing Github Desktop

This is the link to [Github Desktop](https://desktop.github.com/).

The installation process is fairly straight forward but I will be documenting it below.

1) Click Download
![Click Download](http://i.imgur.com/Xb52DHM.png)

2) Wait For the Download to Complete
![Wait For the Download to Complete](http://i.imgur.com/hqxK6yI.png)

3) Open the File
![Open the File](http://i.imgur.com/iSbZv6w.png)

4) Click the Search Icon (the little magnifier)

![Click the Search Icon](http://i.imgur.com/mK3RCPB.png)

5) Type Applications
![Type Applications](http://i.imgur.com/UWSFkRo.png)

6) Drag the Application to the Folder
You may also drag Github Desktop to the icon bar at the bottom of your Mac's screen to keep it there for easier access.
![Drag the Application to the Folder](http://i.imgur.com/UeSUZRI.png)

7) Double Click to Open
![Double Click to Open](http://i.imgur.com/VNcKEr8.png)

8) Click 'Sign into Github.com'
![Click 'Sign into Github.com'](http://i.imgur.com/tvXaLLc.png)

9) Click 'Sign in Using your Browser'
![Click 'Sign in Using your Browser'](http://i.imgur.com/ClRj3Rp.png)

10) Click 'Authorize Desktop'
![Click 'Authorize Desktop'](http://i.imgur.com/1pzSM5U.png)

11) Mission Accomplished.
![Mission Accomplished.](http://i.imgur.com/8GerHup.png)

# Downloading the Repository
1) Head to the project main page and click "clone or download"
![Click 'clone or download'](http://i.imgur.com/nk2WQFN.png)

2) Click 'Open in Desktop'
![Open in Desktop](http://i.imgur.com/aCR5fv3.png)

3) Click 'Open Github Desktop'
![Open Github Desktop](http://i.imgur.com/5Y9zfwX.png)

4) Click 'Clone'
![Click Clone](http://i.imgur.com/mCoR9xo.png)

5) Mission Accomplished
![Mission Accomplished](http://i.imgur.com/7xiiz2C.png)

# Updating your Ruby and installing Homebrew

Most modern MacBooks contains a version of Ruby (normally 2.0.0). This version of ruby is ancient but we can upgrade it in order to run modern Ruby on Rails software. In this next section we will perform the following tasks
1) Install a modern version of ruby
2) Install Bundler

Before we do, let's have a bit of training to make the following sections easier. We will be "opening a terminal" or "opening a terminal session". Most of the management tasks a developer performs within Rails (creating new pages, doing database work) occur within a "terminal session".

## Opening a terminal session.
1) Click the Search Icon (the little magnifier)

![Click the Search Icon](http://i.imgur.com/mK3RCPB.png)

2) Type "terminal" and press Enter
![Type terminal and press Enter](http://i.imgur.com/Jjp0QWe.png)

3) Mission Accomplished.
You may also drag the Terminal entry in the search results to the icon bar at the bottom of your Mac's screen to keep it there for easier access.
![Mission Accomplished](http://i.imgur.com/EkRnKXX.png)

When running commands in the terminal, you need to press "Enter" or "Return" after you type the command.

## Install a modern version of ruby

Installing a new version of ruby is easy but being able to install multiple versions for testing different projects is even better. We will be doing this with [RVM (Ruby Version Manager)](https://rvm.io/).

1) Open a terminal session
![Open a terminal session](http://i.imgur.com/EkRnKXX.png)

2) Execute the command - I have dragged it below for easier access.
    
    `\curl -sSL https://get.rvm.io | bash -s stable`

![Install RVM](http://i.imgur.com/88A1Hkc.png)

3) Install a version of Ruby - At the time of writing, 2.4.0 was a decent version (get coffee, this takes forever)

    `rvm install 2.4.0`

![Install Ruby]([Imgur](http://i.imgur.com/ImSHbxK.png)

You can have RVM use it by default by running `rvm default 2.4.0` followed by `rvm use 2.4.0`

## Install Homebrew

[Homebrew](https://brew.sh/) is not necessarily required to run this project, but it works great when you need a tool or something else for doing Rails development. Anything sexy from Linux that is missing on your MacBook can be installed using Homebrew. It is recommended for installation but not required.

1) Open a terminal session
![Open a terminal session](http://i.imgur.com/EkRnKXX.png)

2) Execute the command - I have dragged it below for easier access.
    
    `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

![Install Homebrew](http://i.imgur.com/bV3xUNm.png)

## Install Bundler

[Bundler](https://bundler.io/) is one of the most used Ruby gem managers. It is used to ensure everything you need to run a project is installed quickly and effectively.

1) Open a terminal session
![Open a terminal session](http://i.imgur.com/EkRnKXX.png) 

2) Execute the command - I have dragged it below for easier access.
    
    `gem install bundler`

![Install Bundler](http://i.imgur.com/wSEz5Jq.png)

# Basic terminal knowledge

There are mountains and mountains of information relating to the terminal. My main objective is to get you to be comfortable moving around, get you to the Rails folder and install all of your requirements using bundler.

## Moving around folders

By default, the terminal will place you at the "home" folder. This is your user folder and should have the same name as your username when logging into your computer.

![Default](http://i.imgur.com/EkRnKXX.png) 

You can see what folders are available by typing `ls` which stands for "list directory contents"

![ls_command](http://i.imgur.com/0A4bRcu.png)

You can go into a folder by typing `cd` followed by the folder's name. For example, I will move into the activescratcher folder and see what's there using `ls`.

Quick Tip: If you use the "Tab" key halfway through typing the folder's name, the terminal can give you suggestions or autofill the rest of a long folder name. This saves you typing and reduces the risk of RSI.

![cd_then_ls](http://i.imgur.com/7m7ueCL.png)

You can go back up one folder by typing `cd ..` and confirm you are back by typing `ls` again.

![back_to_home](http://i.imgur.com/i3ukcdB.png)

## Getting to the Rails folder

By default, newer versions of Github Desktop will download your projects in your home folder under a folder called "Github" under "Documents". Older versions of Github Desktop used to place your projects right at the home folder, just run an `ls` command and check visually for the folder.
![ls_command](http://i.imgur.com/0A4bRcu.png)

You can use the `cd Documents/Github/darnbrokenrails` command to get you to the folder.
![cd_command_to_project](http://i.imgur.com/uswzqll.png)

## Using bundler to install all of your dependencies.

As you saw above, bundler is used to get all of the requirements for an application.
You can install the dependencies by running the terminal command `bundle install` inside your project folder.
![running bundle install](http://i.imgur.com/QU7IEJj.png)

Depending on how many dependencies there are, this may take a while.