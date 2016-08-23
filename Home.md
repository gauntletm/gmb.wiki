# Welcome to the gmb wiki!

## How to install
* save gmb.sh in ~/bin/
* make it executable: **$ chmod 774 gmb.sh**
* if needed, add ~/bin/ to your $PATH: **$ export PATH=$PATH:$HOME/bin**
* save gmbrc (see below) in ~/.config/gmb/ and set it up according to the comments

## gmbrc

    # blog title
    blgt=""
    # keep the quotation marks if the blog title is more than one word

    # blog language, like en-US
    blgl=

    # blog directory on your server, e.g. ~/public_html/blog
    drc=

    # number of entries to keep in rss feed
    # recommending between 15 an 60, depening on how many posts you write per day
    delr=

    # number of entries to keep on the blog's index page
    # use this if you want to use the archive
    # recommending about 10 to 15 for a normal blog and 60 plus for a microblog
    delb=

    # blog url
    # like http://www.example.com/blog.html
    # or http://www.example.com/blog/ if theblog is written toindex.html
    blgu=

    # blog description to use in rss, html meta
    blgd=""

    # turn rss feed and archive on (1) or off (0)
    rss=1
    archive=1

## usage
Invoke gmb by typing gmb.sh, then either hit enter to be prompted for input or hand over the path to a prepared text as an argument to the script before.