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

# Ideas
- Delete customer -> delete from shopingcart, orders, ... where name=asd.. transaction. Not possible in ms this way!
- Rollback when product-- fails then inconsistent order shopiingcart restore how?


