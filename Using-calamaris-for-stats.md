On Rocky 8.5:

```shell
sudo dnf install -y epel-release
sudo dnf install -y calamaris
sudo cat /srv/docker/squid/log/access.log | calamaris
```
