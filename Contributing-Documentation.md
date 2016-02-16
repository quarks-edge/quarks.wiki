# How do I contribute Quarks Documentation?

I was new to both Git and the technologies we use to generate documentation; based on my experience, this is a detailed description of what is involved.  Feel free to fix errors or add your own comments.  The Quarks documentation project is [here](https://github.com/quarks-edge/quarks.documentation).

## Install needed software

* You probably already have [Git](https://git-scm.com/downloads) installed on your machine; you will need it to contribute doc.
* You can use your favorite editor for creating or editing Markdown documents.  I found [Atom](https://atom.io/) to be a good editor for Markdown.
* We use [Jekyll](http://jekyllrb.com/docs/installation/) to generate html from Markdown.  Jekyll does not officially support Windows, but it will work.  I have a Windows 7 machine and found [these instructions](http://jekyll-windows.juthilo.com/) very useful.  I followed them carefully and all seems to be working well.

## Set up your repository
You will need to fork the [quarks-edge/quarks-documentation](https://github.com/quarks-edge/quarks.documentation) and create a local repository.  Read about how to create a fork [here](https://help.github.com/articles/fork-a-repo/).  Make sure you [sync](https://help.github.com/articles/syncing-a-fork/) regularly so you have the latest changes.

## Run Jekyll
You will need to run Jekyll on your machine in order to preview your doc changes.  In order to start Jekyll, you will need a shell.  On my Windows machine, I use Git Bash (which comes as part of your Git installation) to start Jekyll. First cd 
