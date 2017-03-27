The website currently supports Ubuntu 16.04 and Centos 7 for production use. You can use a Mac for development purposes, and Windows is not supported at all at this time.

***

## Mac Development Installation

1. Make sure you have the latest Python 3 packages installed (including pip). You can download Python 3 for Mac over on their site [here](https://www.python.org/downloads/mac-osx/).

2. Install Brew. `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

3. Install Git if you do not have it installed already. `brew install git`

4. Clone this repo with Git. `git clone https://github.com/AuburnACM/AUACM.git`

5. CD to the folder `/../auacm/auacm/` and setup your virtual environment. Do this by executing the following commands:

```
pip install virtualenv
virtualenv flask
CFLAGS='-std=c99' ./flask/bin/pip install -r requirements.txt
```

6. Install npm with

`npm install npm`