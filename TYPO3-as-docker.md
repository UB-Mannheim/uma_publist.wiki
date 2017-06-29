See https://www.martin-helmich.de/de/blog/typo3-cms-docker.html

```
$ docker run -d --name typo3-db \
    -e MYSQL_ROOT_PASSWORD=yoursupersecretpassword \
    -e MYSQL_USER=typo3 \
    -e MYSQL_PASSWORD=yourothersupersecretpassword \
    -e MYSQL_DATABASE=typo3 \
  mariadb:latest \
    --character-set-server=utf8 \
    --collation-server=utf8_unicode_ci
$ docker run -d --name typo3-web \
    --link typo3-db:db \
    -p 80:80 \
  martinhelmich/typo3:7
```
Open `http://localhost` resp. `docker-machine ip` on windows in your browser and finish installation where you have to choose `typo3-db` as host and the user name and password previously configured in the database, i.e.

![typo3-dbconnection](https://user-images.githubusercontent.com/5199995/27635106-1c4c748c-5c06-11e7-9105-0e52cb378277.jpg)

For testing purposes it might be the easiest create an empty page to start from:

![typo3-install-5](https://user-images.githubusercontent.com/5199995/27685143-3664719a-5ccd-11e7-9866-e2fb361da2ff.jpg)
