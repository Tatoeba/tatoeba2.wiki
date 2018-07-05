## Installing Sphinx

1) [Download Sphinx](http://sphinxsearch.com/downloads/archive/). We are using version `2.2.11` in production but you may pick a more recent one if you wish. Choose the version "w/MySQL+PgSQL+libstemmer+id64 support".

2) Create a folder where you will install Sphinx and set up some additional folders for Sphinx to work. In these instructions, we will use the folder `C:\tatoeba\sphinx`. 

3) Extract the zip file into `C:\tatoeba\sphinx\search` and add `C:\Dev\sphinx\search\bin` into your PATH environment variable.

4) Create the additional folders needed by Sphinx, as well as the `.pid` file:
    * C:\Dev\sphinx\indices (folder)
    * C:\Dev\sphinx\log (folder)
    * C:\Dev\sphinx\binlog (folder)
    * C:\Dev\sphinx\searchd.pid (file)

5) Edit the `app/Config/database.php` file in Tatoeba to point to these folders and `.pid` file:
```
	var $sphinx = array(
		'host' => 'localhost',
		'port' => 9312,
		'sphinxql_port' => 9306,
		'indexdir' => 'C:\Dev\sphinx\indices',
		'socket' => '',
		'logdir' => 'C:\Dev\sphinx\log',
		'pidfile' => 'C:\Dev\sphinx\searchd.pid',
		'binlog_path' => 'C:\Dev\sphinx\binlog'
	);
```

## Indexing the sentences

1) Generate the config file (`sphinx.conf`). From the console, go to Tatoeba's root folder then execute:
```
app/Console/cake sphinx_conf > C:\tatoeba\sphinx\sphinx.conf
```

2) Make sure the file generated is encoded with UTF-8. If not, you may use a text editor like Notepad++ to convert the file to UTF-8.

3) Start MySQL if it's not already started, then index the sentences with the following command:
```
indexer --all --rotate -c C:\Dev\sphinxdata\sphinx.conf
```
For ~500,000 sentences it can take about one hour to index. The more sentences, the longer it takes.

4) You will see some errors at the beginning when running the indexation.
```
ERROR: index 'common_index': key 'path' not found.
indexing index 'cjk_common_index'...
ERROR: index 'cjk_common_index': key 'path' not found.
```
You can ignore these errors. They are an artifact of two fake indexes: one for all languages (common_index), and one for Asian languages (cjk_common_index).

## Starting/stopping Sphinx

To start Sphinx:
```
searchd -c C:\tatoeba\sphinx\sphinx.conf
```

To stop Sphinx, you can just `Ctrl + C`.