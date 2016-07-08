## How do I get started?

FFL Project was originally a bunch of code written specific to my fantasy football league.  I did not originally build it with the intention of making it available to others, but have tried to adapt it to be installable.  That said, it's far from perfect.

I'm assuming a LAMP environment.

### Front end installation

1. Create a new database and import fflproject.sql
	mysqladmin -u mydbuser -p create mynewdatabase
	mysql -u mydbuser -p mynewdatabase < fflproject.sql

2. Configure your database settings in codeigniter:
```php
	./application/config/database.php
	$db['default']['hostname'] = '';
	$db['default']['username'] = '';
	$db['default']['password'] = '';
	$db['default']['database'] = '';
```

3. Your webserver needs to allow url rewriting for your site directory for Codeigniter to work.

3. Make sure to set your $config['base_url'] in ./application/config/config.php

4. Change password salt for flexi auth, mailserver setup, recaptcha, etc
Flexi_auth is the Codeigniter authentication library used by FFLProject, look through this configuration file for things you'd like to change: ./application/config/flexi_auth.php

5. Make sure ./.htaccess is correctly rewrites to hide /index.php/ in Codeigniter's URL.  The included .htaccess file should work as long as you are hosting FFLProject from the root of your website.

6. The location ./images/team_logos should be writable by your webserver to store uploaded team logos.

7. - Email templates here: ./application/views/includes/email
   - Email settings: ./application/config/flexi_auth.php (email_reply, site_title)
   - Email server settings: ./application/config/email.php

8. You can now browse to the FFLProject root and be guided through creating the super admin account.


### Prepare the first league.

1. Create a League, the super admin account must do this.

2. An account needs to join the league by using the invite URL of the newly created league.  This can be the super admin user, but I'd recommend not using super admin to participate in leagues.

3. Assign league admin.  This can be done by the super admin, once the newly created league has at least 1 owner.  This new league admin can be used to set up the league specific settings.

4. As league admin, set max teams and max roster, then define positions and scoring.
    PLAYERS WONT SHOW UP IN SEARCH RESULTS UNTIL YOUR LEAGUE HAS POSITIONS DEFINED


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