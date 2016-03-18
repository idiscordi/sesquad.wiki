Welcome to the sesquad wiki!

Some basic infos:

    Nmap scan report for localhost (127.0.0.1)
    Host is up (0.000071s latency).
    Other addresses for localhost (not scanned): 127.0.0.1
    Not shown: 997 closed ports
    PORT     STATE SERVICE
    22/tcp   open  ssh
    80/tcp   open  http
    3306/tcp open  mysql

ServerComms listening on:
    55000/tcp

Using the db server if you need into it directly:

Note the test account in the select * from users line (which basically reads as give me all the everything from this entire table).


    jtvaught@lamp:~/projectfiles$ mysql -h localhost -u handler -p
    Enter password: 
    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 53
    Server version: 5.5.47-0ubuntu0.14.04.1 (Ubuntu)
    
    Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.
    
    Oracle is a registered trademark of Oracle Corporation and/or its
    affiliates. Other names may be trademarks of their respective
    owners.
    
    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
    
    mysql> show databases;
    +--------------------+
    | Database           |
    +--------------------+
    | information_schema |
    | squaddb            |
    +--------------------+
    2 rows in set (0.00 sec)
    
    mysql> use squaddb;
    Reading table information for completion of table and column names
    You can turn off this feature to get a quicker startup with -A
    
    Database changed
    mysql> show tables;
    +-------------------+
    | Tables_in_squaddb |
    +-------------------+
    | users             |
    +-------------------+
    1 row in set (0.01 sec)
    
    mysql> describe users;
    +------------+-------------+------+-----+---------+-------+
    | Field      | Type        | Null | Key | Default | Extra |
    +------------+-------------+------+-----+---------+-------+
    | username   | varchar(20) | YES  |     | NULL    |       |
    | password   | varchar(20) | YES  |     | NULL    |       |
    | email      | varchar(40) | YES  |     | NULL    |       |
    | wins       | int(11)     | YES  |     | NULL    |       |
    | totalgames | int(11)     | YES  |     | NULL    |       |
    | ranking    | int(11)     | YES  |     | NULL    |       |
    | online     | tinyint(1)  | YES  |     | NULL    |       |
    +------------+-------------+------+-----+---------+-------+
    7 rows in set (0.00 sec)
    
    mysql> select * from users;
    +----------+----------+----------------+------+------------+---------+--------+
    | username | password | email          | wins | totalgames | ranking | online |
    +----------+----------+----------------+------+------------+---------+--------+
    | test     | 1234     | test@email.com |    0 |          0 |       0 |      0 |
    +----------+----------+----------------+------+------------+---------+--------+
    1 row in set (0.00 sec)
    
    mysql> 




