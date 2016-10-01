## Install Sphinx

1) Download Sphinx: http://sphinxsearch.com/downloads/release/. Choose the version "w/MySQL+PgSQL+libstemmer+id64 support".

2) Extract it wherever you want. In my case, I renamed the folder from `sphinx-XXXXXXX` to simply `sphinx` and placed it in `C:\Dev`, so that the root path is `C:\Dev\sphinx`. I'll use this folder the rest of these instructions.

3) You need to create some files and folders where Sphinx will store its data. In my case, I created the following:
  * C:\Dev\sphinxdata\indices (folder)
  * C:\Dev\sphinxdata\log (folder)
  * C:\Dev\sphinxdata\searchd.pid (file)
  * C:\Dev\sphinxdata\binlog (folder)

4) You need to edit the `app/config/database.php` file to point to these folders.
```
	var $sphinx = array(
		'port' => 9312,
		'indexdir' => 'C:\Dev\sphinxdata\indices',
		'socket' => '',
		'logdir' => 'C:\Dev\sphinxdata\log',
		'pidfile' => 'C:\Dev\sphinxdata\searchd.pid',
		'binlog_path' => 'C:\Dev\sphinxdata\binlog'
	);
```

5) You need to add `C:\Dev\sphinx\bin` into your PATH environment variable.

# Index the sentences

1) You need to generate a config file (`sphinx.conf`). From the console, go to Tatoeba's root folder, then execute:
```
./cake/console/cake -app app sphinx_conf > sphinx.conf
```

2) From here, there will be a file created in Tatoeba's root folder, named `sphinx.conf`. 
You can move this file wherever you want. In my case, I moved it to `C:\Dev\sphinxdata\sphinx.conf`.

3) I personally run into the issue that the file does not have the correct encoding so whenever 
I generate it, I open it with Notepad++ and change the encoding. The encoding needs to be `UTF-8`.

4) From here, first make sure you have MySQL running, then you can index the sentences with the following command.
```
indexer --all --rotate -c C:\Dev\sphinxdata\sphinx.conf
```
Note that for ~500,000 sentences, it can take about one hour to index. The more sentences, the longer it takes.

5) You will see some errors at the beginning when running the indexation.
```
ERROR: index 'common_index': key 'path' not found.
indexing index 'cjk_common_index'...
ERROR: index 'cjk_common_index': key 'path' not found.
```
You can ignore these errors. This is an explanation from sysko, the developer who did the initial implementation of Sphinx in Tatoeba:

> this error is normal, its just that for factorizing index options i ve
>
> created two ¨fake¨ index one for everyone (common_index)  and one for
>
> asian languages (cjk_common_index).  So nothing to worry about.

# Starting/stopping sphinx

To start Sphinx:
```
searchd -c C:\Dev\sphinxdata\sphinx.conf
```

To stop Sphinx, you can just `Ctrl + C`.