## TAXII Server (with opentaxii)

S-TIP run as a TAXII Server by installing [opentaxii](https://github.com/eclecticiq/OpenTAXII).

This section describes opentaxii installation and link with S-TIP.

### Install S-TIP TXS (TAXII-Server)

```
sudo ./setup_txs.sh
```

### Configuration

Change TAXII server IP address from "10.0..." to your IP address in 3 files.

* Modify `stip-txs/bin/taxii_server` file

 ```
 #!/bin/sh
 export PYTHONPATH=/opt/s-tip/txs/src:/opt/s-tip/rs/src
 export OPENTAXII_CONFIG=/opt/s-tip/txs/conf/config.yaml
 export DJANGO_SETTINGS_MODULE=ctirs.settings

 gunicorn opentaxii.http:app --bind 10.0.3.100:9000 --daemon <- Change "10.0.3.100" to your IP Address
 ```

* Modify `/opt/s-tip/txs/conf/config.yaml` file

```
 domain: "10.0.3.100:9000"  <- Change "10.0.3.100" to your IP Address
 support_basic_auth: yes

 persistence_api:
   class: api.StipTaxiiServerAPI
 :
```

* Modify `/etc/supervisor/conf.d/stip-taxii-server.conf` file
 
```
 [program:stip-taxii-server]
 command =
    gunicorn opentaxii.http:app
        --bind 10.0.3.100:9000 <- Change "10.0.3.100" to your IP Address
        --workers 1
        --log-level info
        --log-file -
        --timeout 300
        --keyfile /etc/supervisor/conf.d/cert/server.key
        --certfile /etc/supervisor/conf.d/cert/server.crt

 environment =
        PYTHONPATH="/opt/s-tip/common/src:/opt/s-tip/rs/src:/opt/s-tip/txs/src",
        OPENTAXII_CONFIG="/opt/s-tip/txs/conf/config.yaml",
        DJANGO_SETTINGS_MODULE="ctirs.settings"

 stdout_logfile = /var/log/opentaxii.log
 redirect_stderr = true
 autostart = true
 autorestart = true
 user=stip
```

* Create **collection** for TAXII Server

1. Log in to RS as admin user and click the menu "Configuration" -> "Taxii Server".

2. Create new TAXII collection (e.g. "my_collection").

3. Click "Detail" and choose **Information Sources** (e.g. s-tip-sns). 
It is necessary that at least one STIX files are stored in S-TIP.
This name is included in STIX file as "stix:InformationSource".

4. Click "Modify & Restart" button.

* Start supervisor service

```
sudo service supervisor restart
```

* Check gunicorn & supervisor service

 Example:
 ```
$ ps aux |grep gunicorn
stip     19782  5.3  0.5  63080 21472 ?        S    01:21   0:00 /usr/bin/python /usr/bin/gunicorn opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300
stip     19788 20.6  2.3 202772 96732 ?        S    01:21   0:00 /usr/bin/python /usr/bin/gunicorn opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300
stip     19792  0.0  0.0  13136  1044 pts/0    S+   01:21   0:00 grep --color=auto gunicorn

$ ps aux |grep supervisor
root     19755  0.0  0.5  65380 21828 ?        Ss   01:21   0:00 /usr/bin/python /usr/bin/supervisord -n -c /etc/supervisor/supervisord.conf
stip     19798  0.0  0.0  13136  1008 pts/0    S+   01:36   0:00 grep --color=auto supervisor
 ```
