ssh into correct server with `ssh clinwiki@servername.clinwiki.org`

if there were schema changes -

* `docker-compose stop`

* `docker rm nodejs` (need to remove old docker node image or it will use it and not rebuild it)

* `docker-compose build`

* `docker-compose up` 


if no schema changes

* `docker-compose build`

* `docker-compose up`
