
docker配置

vim /etc/systemd/system/docker.service.d/http.conf
代理：
[Service]
# Environment="http_proxy=http://192.168.0.45:808/"


vim /usr/lib/systemd/system/docker.service
registry:
daemon --insecure-registry="my.registry.cn:5000"
