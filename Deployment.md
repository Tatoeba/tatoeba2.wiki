This page describes how Tatoeba is being deployed.

# Production website

1. Pull any translations from Transifex and commit them.

2. Create a tag `prod_{YYYY}-{MM}-{DD}` and push everything.
    ```
    $ git tag prod_{YYYY}-{MM}-{DD}
    $ git push
    $ git push --tags
    ```

3. Connect via SSH to the server.

4. Pull the code in the `/var/code` directory and jump to the prod tag that was created.
    ```
    $ cd /var/code
    $ git pull
    $ git checkout prod_YYYY-MM-DD
    ```
4. Run the script to create a prod folder ([create-new-prod-folder.sh](https://gist.github.com/trang/84f353c2cbe0fb025342f0ef1781c107)).
    ```
    $ cd /var
    $ ./create-new-prod-folder.sh --no-dry-run
    ```
5. Activate the new prod folder ([set-prod-folder.sh](https://gist.github.com/trang/8c1407d68436b7132769339625a20d9f)).
    ```
    $ ./set-prod-folder.sh {SHA}
    ```
6. Reload php-fpm to reset the cache.
    ```
    $ systemctl reload php7.0-fpm
    ```

# Dev website

1. Connect via SSH to the server.

2. Go to the website directory and pull the code.
    ```
    $ cd /srv/tatoeba.org/www
    $ git pull
    ```

3. Run migration scripts, if any.
    ```
    $ /bin/cake migrations migrate
    ```

4. Update assets, if needed.
    ```
    $ bin/cake asset_compress build -f
    ```

5. Reload php-fpm to reset the cache.
    ```
    $ systemctl reload php7.0-fpm
    ```