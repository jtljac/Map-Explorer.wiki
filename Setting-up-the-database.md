Map Explorer is setup to use mariadb, however you could probably get away with using Oracle's Mysql database. This program will not setup the database for you, so you must follow these steps

The database must has a schema setup for the program, a user with DELETE, INSERT, SELECT, and Update privilages with that schema.

By default the program looks for a schema called "battlemap", however you can change this in the mysql.properties file as specified [here](https://github.com/jtljac/Map-Explorer/wiki/mysql.properties). You also must specify the username and password in that file.

Once the schema has been setup, you must create 3 tables, the source code contains a file in the root directory called "Database Schema.sql" which will set tables up when executed on the schema, this code is repeated here:
```sql
DROP TABLE IF EXISTS duplicates;
DROP TABLE IF EXISTS tags;
DROP TABLE IF EXISTS maps;

CREATE TABLE maps (
    id INT NOT NULL AUTO_INCREMENT,
    filePath VARCHAR(512) NOT NULL,
    thumbnail BOOLEAN NOT NULL DEFAULT 0,
    width INT NOT NULL,
    height INT NOT NULL,
    squareWidth INT DEFAULT NULL,
    squareHeight INT DEFAULT NULL,
    author VARCHAR(25) DEFAULT NULL,
    uploader VARCHAR(25) NOT NULL,
    uploadDate DATETIME NOT NULL DEFAULT current_timestamp(),
    imageHash VARCHAR(32) DEFAULT NULL,
    toReview BOOLEAN NOT NULL DEFAULT 1,
    PRIMARY KEY (id)
);

CREATE TABLE blacklist (
    imageHash VARCHAR(32) DEFAULT NULL,
    banDate DATETIME NOT NULL DEFAULT current_timestamp(),
    primary key (imageHash)
);

CREATE TABLE tags (
    mapID INT NOT NULL,
    tag varchar(30) NOT NULL,
    PRIMARY KEY (mapID,tag),
    FOREIGN KEY (mapID) REFERENCES maps (id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE TABLE duplicates (
    map1 INT,
    map2 INT,
    pct FLOAT,
    PRIMARY KEY (map1, map2),
    FOREIGN KEY (map1) REFERENCES maps (id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (map2) REFERENCES maps (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```