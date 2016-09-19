vim /etc/systemd/system/docker.service.d/http.conf

[Service]
# Environment="http_proxy=http://192.168.0.45:808/"


/usr/lib/systemd/system/docker.service
daemon --insecure-registry="my.registry.cn:5000"
