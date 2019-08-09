## How do I get started?


### Front end installation

0. Prerequisites

   Install a LAMP stack. Make sure `open_short_tags = On` in your php.ini

1. Create a new database and import fflproject.sql

    ```bash
    mysqladmin -u mydbuser -p create mynewdatabase
    mysql -u mydbuser -p mynewdatabase < fflproject.sql
    ```
2. Configure settings in config.php, place in your site's root directory, not in application/config:
    ```php
    // http:// base url
    $fflp_baseurl = '';

    // Database settings
    $fflp_dbhost = '';
    $fflp_dbname = '';
    $fflp_dbuser = '';
    $fflp_dbpass = '';

    // For email to work
    $fflp_site_title = '';
    $fflp_email_site_title = '';
    $fflp_email_reply_to = "";
    $fflp_smtp_host = 'ssl://smtp.gmail.com'; 
    $fflp_smtp_user = '';
    $fflp_smtp_pass = '';
    $fflp_smtp_port = 465;

    // You should also set these for security
    $fflp_encryption_key = '';
    $fflp_salt = '';
    ```

3. Your webserver needs to allow url rewriting for your site directory for Codeigniter to work.

    1. (Apache) Make sure `.htaccess` correctly rewrites to hide `/index.php/` in Codeigniter's URL.  The included `.htaccess` file should work as long as you are hosting FFLProject from the root of your website.

7. The location `./images/team_logos` should be writable by your webserver to store uploaded team logos.

8. Email templates are located here: `./application/views/includes/email`

9. Browse to the FFLProject root url and you'll be prompted to create a super admin account.



#### Having problems?
* make sure to you have `short_open_tag = On` set in your php.ini config.
* If you are running IIS and live draft/chat are not working, there is a buffer setting that may need adjusting.
(http://php.net/manual/en/function.flush.php#113360)  The following command has been known to disable it.
    * `%windir%\system32\inetsrv\appcmd.exe set config /section:handlers "/[name='PHP54_via_FastCGI'].ResponseBufferLimit:0"`