# Installation Guide

## Software

* [Apache](https://www.apache.org) 2.2/2.4
  * [mod_rewrite](https://httpd.apache.org/docs/current/mod/mod_rewrite.html)
* [PHP](http://php.net) >= 7.1+
  * [gettext](https://www.php.net/manual/book.gettext.php)
  * [mysqlnd](https://www.php.net/manual/book.mysqlnd.php)
  * [intl](https://www.php.net/manual/book.intl.php)
  * [imagick](http://pecl.php.net/package/imagick)
* [MySQL](https://www.mysql.com) or [MariaDB](https://mariadb.org)


## Installation

### Webserver

1. Checkout source code  
`git clone https://github.com/coderkun/questlab.git`
1. Move files to Apache’s [DocumentRoot](http://httpd.apache.org/docs/2.4/mod/core.html#DocumentRoot) or use a [Virtual Host](https://httpd.apache.org/docs/2.4/vhosts/)
1. Make sure all files are readable by Apache (usually user http or www-data)
1. Make the following folders writable by Apache: logs, media, seminarymedia, seminaryuploads, tmp, uploads

### Database

1. Create a new database
<pre>
    CREATE DATABASE questlab
    CREATE USER 'questlab'@'localhost' IDENTIFIED BY 'questlab';
    GRANT ALL PRIVILEGES ON questlab.* TO 'questlab'@'localhost'
</pre>
1. Run script to create tables\
The script creates triggers so either give the user SUPER [privileges](https://mariadb.com/kb/en/mariadb/grant/) or enable [log_bin_trust_function_creators](https://mariadb.com/kb/en/mariadb/replication-and-binary-log-server-system-variables/#log_bin_trust_function_creators)\
`$ mysql -u z -p z < create.sql`
1. Run script to import default values  
`$ mysql -u z -p z < import.sql`


## Configuration

### General

File: [configs/AppConfig.inc](https://github.com/coderkun/questlab/blob/master/configs/AppConfig.inc)

<pre>
    public static $app = array(
        'name'              => 'Questlab',
        'genericname'       => 'The Legend of Z',
        'namespace'         => 'hhu\\z\\',
        'timeZone'          => 'Europe/Berlin',
        'mailsender'        => '',
        'mailcontact'       => '',
        'registration_host' => '',
        'languages'         => array(
            'de'    => 'de_DE.utf8'
        )
    );
</pre>
* `name`: Displayable name of application
* `genericname`: Generic name used internally (_do not change this!_)
* `namespace`: Namespace of this application (_do not change this!_)
* `timeZone`: Timezone of application
* `mailsender`: Sender used for FROM-header in e‑mail notifications
* `mailcontact`: Displayable e‑mail address for contact
* `registration_host`: Limit user registration to this host
* `languages`: Supported languages (_do not change this!_)

### Database

File: [configs/AppConfig.inc](https://github.com/coderkun/questlab/blob/master/configs/AppConfig.inc)

<pre>
    public static $database = array(
        'user'      => 'questlab',
        'host'      => 'localhost',
        'password'  => 'questlab',
        'db'        => 'questlab'
    );
</pre>
* `user`: Name of database user
* `host`: Name of database host
* `password`: Password for database user
* `db`: Name of database to use

### E‑Mail notifications

File: [configs/AppConfig.inc](https://github.com/coderkun/questlab/blob/master/configs/AppConfig.inc)

<pre>
    public static $app = array(
        […]
        'mailsender'        => '',
        […]
    );
</pre>

* `mailsender`: Sender used for FROM-header in e‑mail notifications
<pre>
    public static $mail = array(
        'host'      => '',
        'port'      => 465,
        'username'  => '',
        'password'  => '',
        'secure'    => '',
        'charset'   => 'UTF-8'
    );
</pre>
* `host`: SMTP host to send mails via
* `port`: SMTP port to use
* `username`: Name of SMTP user
* `password`: Password for SMTP user
* `secure`: Transport security to use (e. g. “ssl”)
* `charset`: Charset to use for mails