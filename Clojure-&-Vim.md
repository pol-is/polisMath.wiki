Lisp ecosystems tend towards Emacs it seems, likely because of EmacsLisp. However, there are still quite a few useful things for working with Clojure in the Vim world.

## REPL stuff

There are two basic strategies for working with a Clojure REPL and Clojure source in harmony. Lately, I've been started using Fireplace, but there is a lot to learn here. What I've been doing in the past is using tmux and tslime to move code back and forth between a running REPL and my source files. So I'll include some of my setup for that as well.

### Fireplace et. al

The following seem to work decently together:

* [fireplace](https://github.com/tpope/vim-fireplace): Some REPL-ability, nice functionality for finding docs and so on.

#### Some nice `.vimrc` tidbits...

    vmap e :Eval<enter> "evaluates visual selection
    map E Ve "select and evaluates the current line
    map <leader>e :%Eval<enter> "evaluates entire file

#### Basics...

    `K` - Show docs for function under cursor
    `[d` - Display source code for a function
    `cpp` - evaluate current form
    `cqq` - open up small repl window with current form
    `cqc` - open up small, blank repl window


More to follow...

## Tmux

This is pretty robust, and works with any kind of coding language that supports a REPL, so there is some advantage to that.

First install tmux. Mac users are on their own. Ubuntu can `apt-get install`. Once installed just type `tmux` or `tmux attach` if you already have a session running.

I highly suggest mobbing [my tmuxrc file](https://github.com/metasoarous/dotfiles/blob/master/tmux.conf), as it has more vim-like motion commands. With this, tmux key-commands start with `Ctrl-A` (herein `CA`). Here are a few pointers:

* `CA-|` - **vertically split** current window into two panes
* `CA-_` - **horizontally split** current window into two panes
* `CA-[hjkl]` - move between panes
* `CA-C` - new window
* `CA-[<space>|<backspace>]` - toggle windows
* `CA-,` - name window
* `CA-'` - switch window menu (can find be name)
* `CA-[` - Switch to buffer copy mode.
    * Start selecting text with `<space>`
    * `v` block select mode
    * `<enter>` - copy selection
    * `Ctrl-[U|D]` - Move up and down by half pages
* `CA-]` - insert buffer of text from above
* `CA-?` - help, obviously...

You can also install the [tslime](https://github.com/kikijump/tslime.vim) vim plugin, which lets you select a tmux pane to move stuff back and forth between a REPL runing in another pane. You do this by visual selecting and then typing `Ctrl-C`. The first time you do this in a vim session you will be queried for which session, window and pane you want to paste to. Note that you can generally tab through these, and it will tell you which ones you are using now. So you really just need to specify the pane number (these are just assigned clockwise, but you can always check with `CA-w`). Easy and works with any REPL-able language!
