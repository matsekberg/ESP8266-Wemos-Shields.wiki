# Notes to myself

### Cloning

Clone the repo and clone a detached version of the submodule(s):

    git clone --recursive https://github.com/matsekberg/ESP8266-Wemos-Shields.git

### Updating support submodule

    cd support
    git fetch
    git merge origin/master 

or

    git submodule update --remote

### Comitting

Commit as usual.

    git commit -m "message"

### More info

https://git-scm.com/book/en/v2/Git-Tools-Submodules
