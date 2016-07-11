### Back end installation (python):
* make sure these packages are installed (argparse, nflgame, MySQL-python, tzlocal)

* edit ./python/config.py (make a copy of config-example.py) with your DB credentials and nflgame player-update command


##### Specific Windows instructions (python 2.7)
( Good guide here if you want to have python in your path https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation)
* Install python 2.7 for windows: https://www.python.org/downloads/
* C:\Python27\Scripts>pip.exe install nflgame
* Install MySQL-python
     - Oracle mysql connector: http://dev.mysql.com/downloads/connector/c/6.0.html#downloads
     - Visual C++ Compiler: https://www.microsoft.com/en-us/download/confirmation.aspx?id=44266
     - C:\Python27\Scripts\pip.exe install MySQL-python
* C:\Python27\Scripts\pip.exe install tzlocal
* edit config.py (make a copy of config-example.py)
```python
    DBHOST = ""
    DBUSER = ""
    DBPASS = ""
    DBNAME = ""
    BASEDIR = "c:\\inetpub\\wwwroot\\"
    PLAYER_UPDATE_CMD = ""
```

##### All set?  Here are some commands to run

(For nearly everything, if you don't specify a week, weektype, or year, the current week will be used.  Use --hello if you want to know what it thinks the current week is)

To test, you should be able to update players using:
```python
python update.py --players
```
or if you want to assign generic photos to players
```python
python update.py --players --photos
```
Update nfl schedule for a specific week, or use "all" for the entire year.
```python
python update.py --schedule --year 2016 --week all --weektype reg
```

Update livestats for the current week:
```python
python livestats.py
```
or for a specific week in the past
```python
python livestats.py --year 2015 --week 1 --weektype reg
```

After a week is complete:
Update league standings
```python
python update.py --year 2015 --week 1 --weektype reg --standings
```

Calculate player summary stats (needed to calculate player stats faster).
```python
python update.py --year 2015 --week 1 --weektype reg --summmary
```