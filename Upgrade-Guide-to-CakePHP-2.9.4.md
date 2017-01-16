I'm trying to document what changes were done to the system and things that need to be installed prior to deploying it:

- [Pull request](https://github.com/Tatoeba/tatoeba2/pull/1395)

On Server:

- [Change nginx configuration](https://github.com/Tatoeba/imouto/pull/32/commits/859e0784ddc39beb95036b916ffda18092441af1)
- [Install php5-mcrypt](https://github.com/Tatoeba/imouto/pull/32/commits/95e4ad99fedcb2702fb582fd2f7173b29ffd50ee)
- [Install Composer]()


----

Changed things:

- We now rely on composer to install CakePHP (allowing us to remove cake from the repository)
- PHP_Codesniffer is installed as a dev dependency (via composer)


Suggestions:

- Read the [migration guide](https://book.cakephp.org/2.0/en/appendices/2-0-migration-guide.html)! 
- Do NOT monkey-patch CakePHP, try to fix things upstream to avoid later upgrade hell (https://github.com/Tatoeba/tatoeba2/commits/dev/cake was really difficult to sift through)
- Stop the `&$object` madness. Objects are passed by reference anyway.