## Introduction 

If you are a Linux or Mac user, we recommend that you use [Imouto][1] to install Tatoeba so that you do not have to configure everything manually.

This article describes how to setup Tatoeba **manually** and is written primarily for Windows users as [Imouto][1] won't work on Windows.

Note that we will describe a setup that is easy to follow for people new to Web development. You are free to deviate from the instructions if you are more advanced.

We will also describe only the **minimal installation**. Not all the features will work after you have followed these instructions (such as the search or the transcriptions).

**TL;DR** The main basic steps to install Tatoeba locally can be summarized as followed:

* Clone git repo.
* Run `composer install`.
* Create database and import some initial data. 
* Create config file (app_local.php).

The details are described below.

[1]: https://github.com/Tatoeba/imouto


## Install the required tools

1) Install [XAMPP 7.0.30](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.0.30/). 
    * Download `xampp-win32-7.0.30-0-VC14-installer.exe`.
    * Note: it is on purpose not the latest version of XAMPP because we want to use PHP 7.0.x.
2) Install Git for Windows from [https://git-scm.com/](https://git-scm.com/).
    * This comes with an extra tool: Git Bash. We will be using Git Bash to run various commands.
3) Install Composer from [https://getcomposer.org/download/](https://getcomposer.org/download/).
    * Click on the link "Composer-Setup.exe" on that page.
    * During the installation, in the 2nd step (Choose the command-line PHP you want to use), it should be `C:\xampp\php\php.exe`.

## Download the source code and install the dependencies

* Open Git Bash and enter the following commands to download the source code:
```
$ cd /c/xampp/htdocs
$ git clone https://github.com/Tatoeba/tatoeba2.git
```

* Then install the dependencies:
```
$ cd tatoeba2
$ composer install
```

## Set up the database

* Create the database:
```
$ export PATH=$PATH:"/c/xampp/mysql/bin"
$ mysql -u root -e "create database tatoeba"
```

* Create the tables:
```
$ for table in docs/database/tables/*.sql; do mysql -u root tatoeba < "$table"; done
```

* Import default users and groups:
```
$ mysql -u root tatoeba < docs/database/import/groups.sql
$ mysql -u root tatoeba < docs/database/import/users.sql
```

* Set up user permissions:
```
$ sh docs/database/acl/acos
$ sh docs/database/acl/aros
$ sh docs/database/acl/aros_acos
```

## Configure Tatoeba

Create the config file by copying the config template:
```
$ cd config
$ cp app_local.php.template app_local.php
```

Then open `app_local.php` and replace this:
```
	'username' => '{{mysql_user}}',
	'password' => '{{mysql_password}}',
	'database' => '{{mysql_db_name}}',
```
by this:
```
	'username' => 'root',
	'password' => '',
	'database' => 'tatoeba',
```

## Configure PHP

Open `C:\xampp\php\php.ini` and search for `short_open_tag`. 

Replace this:
```
short_open_tag = Off
```
by this:
```
short_open_tag = On
```

## Configure Apache

Open `C:\xampp\apache\httpd.conf` and search for `htdocs`. 

Replace this:
```
DocumentRoot "C:/xampp/htdocs"
<Directory "C:/xampp/htdocs">
```
by this:
```
DocumentRoot "C:/xampp/htdocs/tatoeba2"
<Directory "C:/xampp/htdocs/tatoeba2">
```

## Browse Tatoeba locally

* Open XAMPP control panel and start Apache and MySQL.
* Go to http://localhost. You should see the Tatoeba homepage (with a blank space where the random sentence usually is).
* You can log in with one of the usernames from the list of members (http://localhost/users/all). The password for all the users is `123456`.