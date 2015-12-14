Welcome to the monolith.webshop wiki!
# What was done:
- Install Ubuntu 14.0.2 (encrypt) -> upgrade to 14.0.4
- make dir /work and /tools
- Install Webstorm with Student license
- Install Nodejs and build-essential (package registry npm is included) from https://nodejs.org/en/download/package-manager/
- install mysql: sudo apt-get install mysql-server 
- install git: sudo apt-get install git
- create new ws nodejs express project
- add project to git with vcs -> import -> create local
- install mysql node module (integrate into dependencies, check with npm list in project folder)
- create mysql db, tables ...
- basic-auth module installed (but useless bc sessions!)
- jsonwebtoken module and cookies module installed
- express-session module installed

# Ideas
- Delete customer -> delete from shopingcart, orders, ... where name=asd.. transaction. Not possible in ms this way!
- Rollback when product-- fails then inconsistent order shopiingcart restore how?

# Differences
- no foreign key on delete cascade -> less consistent, more database operations (1 -> 3)
- no db operation chain in transaction -> no rollbacks, less consistent, handle failure 
- session for anonym across different services / instances?

# TIL
- Mysql Database cocurrent transactions force commit/rollback within session/connection
- 4 isolation levels, serializable might lead to deadlocks





