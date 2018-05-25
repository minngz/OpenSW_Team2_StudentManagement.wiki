# git commands summary

check environment of git

`$ git config --list`

`$ git config --global --list`

initial setting

    $ git config --global user.name "Your Name"
    $ git config --global user.email your.email@example.com
    $ git config --global core.editor "sublime_text -w"
    $ git config --global merge.tool vimdiff
    $ git config --global color.ui true

change git diff tool with meld

    $ git config --global diff.external meld
    $ git diff filename
    Usage: 
      meld                        Start with an empty window
      meld <file|dir>             Start a version control comparison
      meld <file> <file> [<file>] Start a 2- or 3-way file comparison
      meld <dir> <dir> [<dir>]    Start a 2- or 3-way directory comparison
      meld <file> <dir>           Start a comparison between file and dir/file

    meld: error: too many arguments (wanted 0-3, got 7)
    external diff died, stopping at src/transferlistfilterswidget.h.


`git init` initialise a repository

`git commit` commit changes to the repository

-a automatically stage existing files

-m add commit message directly

`git log` show changes in commits

`git diff` compare repository with last commit

`git clone` clone a remote repository

`git push` push your committed changes to the remote repository

-u origin set the remote repository branch you want to commit to

`git pull` download changes from remote repository