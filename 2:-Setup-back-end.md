### Back end installation (Python 2.7):

#### Install Python Packages

##### Linux
* make sure these packages are installed (argparse, nflgame, MySQL-python, tzlocal)

* **nflgame** is actively maintained under a different fork, you'll likely want to use https://github.com/derek-adair/nflgame, or `pip install nflgame-redux`

##### Windows
( Good guide here if you want to have python in your path https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation)
* Install python 2.7 for windows: https://www.python.org/downloads/
* `C:\Python27\Scripts>pip.exe install nflgame-redux`
* Install MySQL-python
     - Oracle mysql connector: http://dev.mysql.com/downloads/connector/c/6.0.html#downloads
     - Visual C++ Compiler: https://www.microsoft.com/en-us/download/confirmation.aspx?id=44266
     - `C:\Python27\Scripts\pip.exe install MySQL-python`
* `C:\Python27\Scripts\pip.exe install tzlocal`

#### Edit config.py
* make a copy of `python\config-example.py`
```python
    DBHOST = ""
    DBUSER = ""
    DBPASS = ""
    DBNAME = ""
    BASEDIR = "c:\\inetpub\\wwwroot\\"
    PLAYER_UPDATE_CMD = ""
```

#### All set?  Test it out!

To test, you should be able to update players (make sure you set PLAYER_UPDATE_CMD) using:
```
python update.py --players
```