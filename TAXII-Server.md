## TAXII Server (with opentaxii)

S-TIP runs as a TAXII Server by installing [opentaxii](https://github.com/eclecticiq/OpenTAXII).

This section describes opentaxii installation and link with S-TIP.

### Install S-TIP TXS (TAXII-Server)

```
sudo ./setup_txs.sh
```

### Configuration

Change the TAXII server IP address from "10.0..." to your IP address in 3 files.

* Modify `stip-txs/bin/taxii_server` file

 ```
 #!/bin/sh
 export PYTHONPATH=/opt/s-tip/txs/src:/opt/s-tip/rs/src
 export OPENTAXII_CONFIG=/opt/s-tip/txs/conf/config.yaml
 export DJANGO_SETTINGS_MODULE=ctirs.settings

 gunicorn3 opentaxii.http:app --bind 10.0.3.100:9000 --daemon <- Change "10.0.3.100" to your IP Address
 ```

* Modify `/opt/s-tip/txs/conf/config.yaml` file

```
 domain: "10.0.3.100:9000"  <- Change "10.0.3.100" to your IP Address
 support_basic_auth: yes

 persistence_api:
   class: api.StipTaxiiServerAPI
 :
```

* Modify `/etc/supervisor/conf.d/stip-taxii-server.ini` file
 
```
 [program:stip-taxii-server]
 command =
    gunicorn3 opentaxii.http:app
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

TAXII Server works **HTTPS** by default.
For http, remove the following lines.
```
        --keyfile /etc/supervisor/conf.d/cert/server.key
        --certfile /etc/supervisor/conf.d/cert/server.crt
```

* Create a **collection** for TAXII Server

1. Log in to RS as admin user and click the menu "Configuration" -> "Taxii Server".

2. Create new TAXII collection (e.g. "my_collection").

3. Click "Detail" and choose **Information Sources** (e.g. s-tip-sns). 
At least one STIX file must be stored in S-TIP.
This name is included in the STIX file as "stix:InformationSource".

4. Click "Modify & Restart" button.

* Start supervisor service

```
sudo supervisord -c /etc/supervisor/supervisord.conf
supervisorctl restart all
```

* Check gunicorn & supervisor service

 Example:
 ```
$ ps aux |grep gunicorn3
stip      8543  0.0  0.5  61456 23724 ?        S    10:11   0:00 /usr/bin/python3 /usr/bin/gunicorn3 opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300 --keyfile /etc/supervisor/conf.d/cert/server.key --certfile /etc/supervisor/conf.d/cert/server.crt
stip      8546  0.4  2.7 319656 111360 ?       Sl   10:11   0:01 /usr/bin/python3 /usr/bin/gunicorn3 opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300 --keyfile /etc/supervisor/conf.d/cert/server.key --certfile /etc/supervisor/conf.d/cert/server.crt
stip      8914  0.0  0.0  13136   984 pts/1    S+   10:15   0:00 grep --color=auto gunicorn

$ ps aux |grep supervisor
stip      8543  0.0  0.5  61456 23724 ?        S    10:11   0:00 /usr/bin/python3 /usr/bin/gunicorn3 opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300 --keyfile /etc/supervisor/conf.d/cert/server.key --certfile /etc/supervisor/conf.d/cert/server.crt
stip      8546  0.3  2.7 319656 111360 ?       Sl   10:11   0:01 /usr/bin/python3 /usr/bin/gunicorn3 opentaxii.http:app --bind 10.0.3.100:9000 --workers 1 --log-level info --log-file - --timeout 300 --keyfile /etc/supervisor/conf.d/cert/server.key --certfile /etc/supervisor/conf.d/cert/server.crt
stip      8966  0.0  0.0  13136  1060 pts/1    S+   10:17   0:00 grep --color=auto supervisor
root     12814  0.0  0.5  77404 21400 ?        Ss   Dec25   0:09 /usr/bin/python3 /usr/local/bin/supervisord
```

* Automatic start

Following is an example on Ubuntu.

1. Download [initscripts](https://gist.github.com/danmackinlay/176149) for supervisord.
Then specify DAEMON_ARGS as "-c /etc/supervisor/supervisord.conf".

2. Create supervisord script

```
sudo vi /etc/init.d/supervisord
sudo chmod +x /etc/init.d/supervisord
sudo update-rc.d supervisord defaults
```

3. Create systemd service

```
sudo vi /lib/systemd/system/supervisord.service
```
Specify "ExecStart=/etc/init.d/supervisord start".

4. Enable service

```
sudo systemctl enable supervisord
```
