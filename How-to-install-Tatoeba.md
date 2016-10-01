This article explains all the steps required to install Tatoeba manually. It is meant primarily for developers who are using Windows and therefore cannot use [Imouto][1] to install Tatoeba.

If you are a Linux or Mac user, we highly recommend that you use [Imouto][1] to install Tatoeba so that you do not have to configure everything manually.

[1]: https://github.com/Tatoeba/imouto


## 1. Required tools

* You will need the usual Apache/PHP/MySQL. [XAMPP](http://www.apachefriends.org/) will do the trick. It should be fine to use the most recent stable version of XAMPP (currently 5.6.24). Using too old a version can create problems.
* You will need a Git client. You can use [Github for Windows](https://windows.github.com/).

For your information, in the production server, we use the following versions:
- Nginx 1.2.1 (though it is completely fine if you use Apache for local development)
- MySQL 5.5.38
- PHP 5.4.4


## 2. Download the source code

Clone our [Git repository](https://github.com/Tatoeba/tatoeba2). You can use the GitHub GUI or this command:

```
git clone https://github.com/Tatoeba/tatoeba2.git
```

If you are using XAMPP, make sure that your local repository is stored under ```xampp\htdocs``` (for example, ```c:\xampp\htdocs```). Otherwise there may be permissions issues.


## 3. Set up a virtual host

The point of setting up a virtual host is that instead of going to a URL like `http://localhost/tatoeba2`, you go to a custom URL. In this article we will use `http://tatoeba.dev/` for the custom URL.

This is needed because CakePHP (the framework on which Tatoeba's code is based) will not handle the URL rewriting properly if you try to browse through a subdirectory. You will get an error that says something like "The action tatoeba2 is not defined in controller PagesController".

Here's briefly how to set up a virtual host.

1) You will need to find your httpd-vhosts.conf file and add a section like this to the end:

```
<VirtualHost *:80>
    DocumentRoot "C:\xampp\htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
  DocumentRoot "C:\xampp\htdocs\tatoeba2"
  ServerName tatoeba.dev
  <Directory "C:\xampp\htdocs\tatoeba2">
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```

If you are using XAMPP, this file should be in `C:\xampp\apache\conf\extra`.


2) You will need to to edit your hosts file (which you may find in `C:\Windows\System32\drivers\etc`) and add:

```
127.0.0.1    tatoeba.dev
```

To edit your hosts file on Windows, make sure that:
* your folder view options are not set up to hide system files (or you won't be able to see the hosts file)
* you are editing as administrator (or you won't be able to save your changes) 



You should be able to find a more detailed tutorial by googling it. Here are some links:

* http://sawmac.com/xampp/virtualhosts/ (Windows)
* http://austinpassy.com/tutorials/setting-up-virtual-hosts-wordpress-multisite-with-xampp-on-windows-7/ (Windows)
* https://www.youtube.com/watch?v=n9BB_-VLoaY (Windows)
* http://f6design.com/journal/2012/03/11/configuring-virtualhosts-in-xampp-on-mac/ (Mac)



## 4. Create the config files

### 4.1. core.php

Create a copy of the file `app/config/core.php.template` in the same directory and name it `core.php`.

Make sure you have the search and autotranscription disabled. Otherwise some error messages may be generated because you won't have the necessary tools installed. You can enable them later.

```
Configure::write('Search.enabled', false);
Configure::write('AutoTranscriptions.enabled', false);
```


### 4.2. database.php

Create a copy of the file `app/config/database.php.template` in the same directory and name it `database.php`.

In the file `app/config/database.php`, set your MySQL login, password and database in the $default array. For instance, if your login is `root`, your password is empty, and your database name is `tatoeba`, you will have the following:

```
    var $default = array(
        'driver' => 'mysql',
        'persistent' => false,
        'host' => 'localhost',
        'login' => 'root',
        'password' => '',
        'database' => 'tatoeba',
        'prefix' => '',
        'encoding' => 'utf8'
    );
```
If you are using a PHP version older than 5.4.4, you may have to change the driver from `mysql` to `mysqli`.

You don't have to worry about the rest of the file at this stage.



## 5. Database

### 5.1. Create the database

The name you use for your database needs to be the name you've set in `app/core/database.php`. In this article, we use the name `tatoeba`. 

Make sure you have started Apache and MySQL from the XAMPP Control Panel. Now you can issue "mysql -u root" to start MySQL from a prompt. Issue these commands:

```
CREATE DATABASE tatoeba;
USE tatoeba;
```

### 5.2. Create the tables and import the data

#### From Trang's database

The easiest solution is to download the copy of [Trang's local database](https://dl.dropboxusercontent.com/u/953908/tatoeba/tatoeba_database.zip) (**60 MB**). It contains data from 2010, with around 600K sentences. You can import the database with the following command (where you can omit "-p password" if you are using an empty password):

```
mysql -u username [-p password] database_name < tatoeba_database.sql
```

It can take anywhere from ten minutes to an hour, depending on your computer.

Once the database is imported, you will need to execute some of the scripts in `docs/database/updates`, to ensure that the database structure is up to date. The current `tatoeba_database.sql` file was exported on 2015-05-10, so execute all the scripts in `docs/database/updates` that are strictly newer: `2015-05-24.sql`, `2015-06-04.sql`, etc.

Until [issue #1312](https://github.com/Tatoeba/tatoeba2/issues/1312) is fixed, you will also need to execute two scripts in `docs/database/tables`: `vocabulary.sql` and `users_vocabulary.sql`.

Finally, you will need to execute the scripts in `docs/database/triggers`.

Within this database, the passwords for all users have been set to `123`, except for user `TRANG`, whose password is `1234`.

#### From the scripts in docs/database

Another solution is to execute all the scripts in this order:

* scripts in `docs/database/tables`
* scripts in `docs/database/triggers`
* scripts in `docs/database/import`

This will create an almost empty database. There will be no sentence and only a few users. Once the tables are created, you will be able to log in with one of the following usernames: 

* admin
* corpus_maintainer
* advanced_contributor
* contributor
* inactive
* spammer

The passwords are `123456` for all these usernames.


## Other things you may have to configure

If you have completed everything above, you should normally be able to go to http://tatoeba.dev and see Tatoeba running, and you should be able to log into an account. If it is not working, you may need to configure a few more things.
	

### tmp folder writable

Make sure your `/app/tmp/cache` and all folders in it (models, persistent, views) are writable. 

### thread_stack for XAMPP on a Mac

You'll need to increase the value of thread_stack from the default 64K to 256K.
`/Applications/XAMPP/xamppfiles/etc/my.cnf`
`thread_stack = 256K`

### short_open_tag = On

Make sure `<?` is allowed as an open tag. In your `php.ini`, check that you have:

```
    short_open_tag = On
```

### acl file

1) Create a script in your root folder. For instance, on Windows, you could call it acl.bat.

2) Copy-paste this code into the file:

```
CALL cake schema create DbAcl

for /f "tokens=*" %%a in (docs/database/acl/acos) do (
    CALL %%a
)

for /f "tokens=*" %%a in (docs/database/acl/aros) do (
    CALL %%a
)

for /f "tokens=*" %%a in (docs/database/acl/aros_acos) do (
    CALL %%a
)

PAUSE
```

3) Add these lines to the docs/database/acl/aros file:

```
    cake acl create aro Group.1 User.5
    cake acl create aro Group.2 User.6
```

These will give you two users, TRANG and MUIRIEL. TRANG (User.5) will have the permissions of an admin (Group.1), and MUIRIEL (User.6) will have the permissions of a corpus maintainer (Group.2) You can always add more lines later to give you additional users.

4) Make sure that cake/console/cake is on your path. 

5) Run the batch file.

6) Answer "y" ("yes") twice when prompted to drop the tables and create new ones. The script executes the commands in the `aco`, `aro` and `aros_acos` files in `docs/database/acl`. These files define the permissions.


## Other Things to Install

These can be ignored for local development of the code, but need to be installed in order to get the app fully operational.

* `imagick` (for resizing images for profile avatars)
* Sphinx search engine (see [Running Sphinx with Tatoeba on Windows](https://github.com/Tatoeba/tatoeba2/wiki/Running-Sphinx-with-Tatoeba-on-Windows))
* Furigana
* `suggestd` for tag autocompletion (TODO: add link with explanation of how to compile/use it)
* `sinoparserd` for transliteration for Chinese/Cantonese (TODO: add more explanation)
* `tatodetect` for language autodetection  