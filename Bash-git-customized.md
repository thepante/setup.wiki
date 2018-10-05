![](https://i.imgur.com/O3SONMA.png)  
I have the user symbol that display the actual status of my local git repos. When in bash I am at a git repository, it will indicate the branch right next to the path. The user symbol (don't know how is called, but the `$` or `#`) color represent the status (if file changed, new, deleted, etc).  

- `$ Yellow` files edited/renamed, ahead, dirty directory
- `$ Red` files deleted
- `$ Blue` new files
- `$ Magenta` untracked files

Why color and not additional symbols (+, *, -, etc) to represent the status? Because I wanted the lines strictly aligned xD, so if you add symbols, it will have the $ in different position. Colors are subtle enough information for me. 
  
**Also, I use a couple of alias:**
- `commit` represents `git add .` and then `git commit` commands. So I use for example: `commit fixed colors` and that will add new files (if) and make a commit with the message "fixed colors".
- `push` will do `git push`, I save to type 4 keys only, but anyways its convenient lol  
  
**I had it in the `.bashrc` lines [#119 to #185](https://github.com/thepante/setup/blob/master/.bashrc#L119) the section related to that.** 

---

> ### NOTE THAT THIS CODE IS REALLY MESSY -I'am noob- TRYING TO FIGURE OUT TO GET THIS WORKING AS EXPECTED...

  ---

# Git with symbol color  
This dirty code for the `~/.bashrc` will add a simply color to the symbol, indicating the repo status. 
```bash   
    cc0='\e[0m' # setear default
    cc1='\e[1;31m' # rojo
    cc2='\e[1;33m' # amarillo
    cc3='\e[1;34m' # azul
    cc4='\e[1;35m' # magenta
    cc5='\e[1;00m' # limpieza ?
    cc6='\033[01;31m' # color branch -- ex \[\e[01;00m\e[2m\]

    # get current branch in git repo
    function parse_git_branch() {
    BRANCH=`git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/\1/'`
    if [ ! "${BRANCH}" == "" ]
    then
        STAT=`parse_git_dirty`
        printf "${cc6}[${BRANCH}]${cc0}${STAT}"
    else
        printf "${cc0}"
    fi
    }

    # get current status of git repo
    function parse_git_dirty {
    status=`git status 2>&1 | tee`
    dirty=`echo -n "${status}" 2> /dev/null | grep "modified:" &> /dev/null; echo "$?"`
    untracked=`echo -n "${status}" 2> /dev/null | grep "Untracked files" &> /dev/null; echo "$?"`
    ahead=`echo -n "${status}" 2> /dev/null | grep "Your branch is ahead of" &> /dev/null; echo "$?"`
    newfile=`echo -n "${status}" 2> /dev/null | grep "new file:" &> /dev/null; echo "$?"`
    renamed=`echo -n "${status}" 2> /dev/null | grep "renamed:" &> /dev/null; echo "$?"`
    deleted=`echo -n "${status}" 2> /dev/null | grep "deleted:" &> /dev/null; echo "$?"`
    bits=''
    if [ "${renamed}" == "0" ]; then
        printf "${cc2}"
    fi
    if [ "${ahead}" == "0" ]; then
        printf "${cc2}"
    fi
    if [ "${newfile}" == "0" ]; then
        printf "${cc3}"
    fi
    if [ "${untracked}" == "0" ]; then
        printf "${cc4}"
    fi
    if [ "${deleted}" == "0" ]; then
        printf "${cc1}"
    fi
    if [ "${dirty}" == "0" ]; then
        printf "${cc2}"
    fi
    if [ ! "${bits}" == "" ]; then
        echo "${bits}"
    else
        echo ""
    fi
    }

    export PS1="\[\033[01;32m\]\u@\h \[\033[00m\]\[\033[01;34m\]\w\`parse_git_branch\` \$ \[\e[0m\]"
```

# Aliases  
This is simpler. Here to get the _git add ._ and _git commit_ with a `commit` only:  
```bash
function commit () { 
    git add . && git commit -m "$*"
}
```
  
And a basic `push` to do _git push_:
```bash
alias push='git push'
```  

---
[**Here is all the .bashrc for reference.**](https://github.com/thepante/setup/blob/master/.bashrc)  
**Remember to reload the file:** `source ~/.bashrc`