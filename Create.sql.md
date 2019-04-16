```
create database casbin character set utf8;
grant all on casbin.* to 'casbin'@'%' identified by 'maxinfo';
grant all on casbin.* to 'casbin'@'localhost' identified by 'maxinfo';

flush privileges;

GRANT ALL ON casbin.* TO casbin@'%' IDENTIFIED BY 'maxinfo' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON casbin.* TO 'casbin'@'%' WITH GRANT OPTION;
```