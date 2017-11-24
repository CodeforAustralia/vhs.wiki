**27th of September, 2017**

Today we needed to run a bash script that updated a MySQL database. Obviously we could not introduce the username and password into the source code (especially as it’s hosted in a git repo on github.) What to do?

Well, mysql has a configuration file **_my.cnf_** where you can configure a default login for mysql client of any sort, including command line (which is what we want.) 

To create default login credentials for mysql you might want to do the following:-

1\. First locate the mysql configuration file to edit

```{r, engine='bash', count_lines}
$ locate my.cnf
/etc/alternatives/my.cnf
/etc/mysql/my.cnf
/etc/mysql/my.cnf.fallback
/var/lib/dpkg/alternatives/my.cnf
$ ll /etc/alternatives/my.cnf
lrwxrwxrwx 1 root root 20 Sep 10 10:13 /etc/alternatives/my.cnf -> /etc/mysql/mysql.cnf
$ sudo vim /etc/mysql/mysql.cnf
```

2. Now add the following for your default login at the command line:-

```{r, engine='bash', count_lines}
[mysql]
user=<your_database_user_name>
password=<your_secure_password>
```

3. Save the file

4. Subsequently, test that your default login works:-

```{r, engine='bash', count_lines}
$ mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 5483
Server version: 5.7.20-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2017, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> quit
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 1348
Server version: 5.7.19-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2017, Oracle and/or its affiliates. All rights reserved.

OracleBye
$
```

We found the following helpful:-
[https://stackoverflow.com/questions/2482234/how-to-know-mysql-my-cnf-location](https://stackoverflow.com/questions/2482234/how-to-know-mysql-my-cnf-location)