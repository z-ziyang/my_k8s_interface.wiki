
docker配置

vim /etc/systemd/system/docker.service.d/http.conf
代理：
[Service]
# Environment="http_proxy=http://192.168.0.45:808/"


vim /usr/lib/systemd/system/docker.service
registry:
ExecStart=/usr/bin/docker daemon --insecure-registry="my.registry.cn:5000" -s devicemapper --storage-opt dm.datadev=/dev/cpsVG/docker-data --storage-opt dm.metadatadev=/dev/cpsVG/docker-metadata $OPTIONS \
          $DOCKER_STORAGE_OPTIONS \
          $DOCKER_NETWORK_OPTIONS \
          $ADD_REGISTRY \
          $BLOCK_REGISTRY \
          $INSECURE_REGISTRY
修改配置
vim /etc/sysconfig/docker 

参考修改文章：
http://www.cnblogs.com/lienhua34/p/4922130.html
http://www.zhihu.com/question/24852884