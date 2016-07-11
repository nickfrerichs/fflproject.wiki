## How do I get started?


### Front end installation

1. Create a new database and import fflproject.sql
```bash
****mysqladmin -u mydbuser -p create mynewdatabase
****mysql -u mydbuser -p mynewdatabase < fflproject.sql
```
2. Configure your database settings in codeigniter:
```php
./application/config/database.php
$db['default']['hostname'] = '';
$db['default']['username'] = '';
$db['default']['password'] = '';
$db['default']['database'] = '';
```

3. Your webserver needs to allow url rewriting for your site directory for Codeigniter to work.

4. Make sure to set your $config['base_url'] in ./application/config/config.php

5. Change password salt for flexi auth, mailserver setup, recaptcha, etc
Flexi_auth is the Codeigniter authentication library used by FFLProject, look through this configuration file for things you'd like to change: ./application/config/flexi_auth.php

6. Make sure ./.htaccess is correctly rewrites to hide /index.php/ in Codeigniter's URL.  The included .htaccess file should work as long as you are hosting FFLProject from the root of your website.

7. The location ./images/team_logos should be writable by your webserver to store uploaded team logos.

8. - Email templates here: ./application/views/includes/email
   - Email settings: ./application/config/flexi_auth.php (email_reply, site_title)
   - Email server settings: ./application/config/email.php

9. You can now browse to the FFLProject root and be guided through creating the super admin account.



