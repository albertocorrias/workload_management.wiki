This page lists some useful commands to investigate issues on the cloud server

* To restart gunicorn ```sudo systemctl restart gunicorn``` (maybe preceded by ```sudo systemctl daemon-reload```)
* To restart nginx ```sudo systemctl restart nginx```
* To check the status of the socket ```sudo systemctl status gunicorn```
* Examining system log files ```sudo cat /var/log/syslog```
* To check the status of postgreSQL ```sudo systemctl status postgresql```
* gunicorn logs can be accessed via ```sudo journalctl -u gunicorn``` and ```sudo journalctl -u gunicorn.socket```
* nginx logs can be viewed ```sudo journalctl -u nginx``` (but also files at ```/var/log/nginx/```, which include error.log and access.log)