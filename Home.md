Welcome to the my_k8s_interface wiki!
class NotifyK8sService(object):
    def __init__(self, k8s_ip, k8s_port, ca_path, k8s_crt_path, k8s_token_path):
        self.__conf_doc = {
            "clusters": [
                {
                    "name": "self",
                    "cluster": {
                        "server": "http://{}:{}".format(k8s_ip, k8s_port),
                        # "certificate-authority": Config.ca_path
                    },
                },
            ],
            "users": [
                {
                    "name": "self",
                    "user": {
                        "client-certificate": k8s_crt_path,
                        "client-key": k8s_token_path,
                    },
                },
            ],
            "contexts": [
                {
                    "name": "self",
                    "context": {
                        "cluster": "self",
                        "user": "self",
                    },
                }
            ],
            "current-context": "self",
        }
        print self.__conf_doc
        self.api = pykube.HTTPClient(pykube.KubeConfig(self.__conf_doc), verify=True)
        # 通知其他模块
        # self.net_service = NotifyNetService()
        # self.router_service = NotifyRouterService()
        # self.lifecycle_service = NotifyLifeCycleService()
        # 增加etcd
        self.__saver = EndpointSaver()

    def deploy_rc(self, rc_info):
        try:
            pykube.ReplicationController(api=self.api, obj=rc_info).create()
        except KubernetesError as e:
            #LOG.error("Kubernetes deploy rc failed: " + e.message)
            print ("Kubernetes deploy rc failed: " + e.message)
            return -1
        return 0

    def scaling_rc(self, rc_info, rc_num):
        try:
            pykube.ReplicationController(api=self.api, obj=rc_info).scale(rc_num)
        except ArithmeticError as e:
            # #LOG.error("Kubernetes scaling rc failed: " + e.message)
            print ("Kubernetes scaling rc failed: " + e.message)
            return -1
        return 0

    def delete_rc(self, rc_info):
        try:
            pykube.ReplicationController(api=self.api, obj=rc_info).delete()
        except KubernetesError as e:
            # LOG.error("Kubernetes delete rc failed: " + e.message)
            print ("Kubernetes delete rc failed: " + e.message)
            return -1
        return 0

    def get_pods_by_selectors(self, selectors):  # 根据labels筛选获取对应的pod 信息
        try:
            pods = pykube.Pod.objects(self.api).filter(namespace=None, selector=selectors)
            # pods.response['kind'] 返回kind信息
            # pods.response['apiVersion']
            # pods.response['metadata']
            pod_list = pods.response['items']
            return pod_list  # 返回 pod详细信息列表
        except KubernetesError as e:
            # LOG.error("Kubernetes get rc failed: " + e.message)
            print ("Kubernetes get pods failed: " + e.message)
            return -1

    def get_pod_by_name(self, name):  # 效率低
        try:
            pods = pykube.Pod.objects(self.api).filter(namespace=None, selector=None)
            all_pod_list = pods.response['items']
            if all_pod_list is None or len(all_pod_list) == 0:
                return -1
            for pod in all_pod_list:
                if pod['metadata']['name'] == name:
                    return pod
        except KubernetesError as e:
            # LOG.error("Kubernetes get rc failed: " + e.message)
            print ("Kubernetes get rc pods failed: " + e.message)
            return -1

    def deploy_pod(self, pod_info):  # 部署pod
        try:
            pykube.Pod(api=self.api, obj=pod_info).create()
        except KubernetesError as e:
            # LOG.error("Kubernetes deploy pod failed: " + e.message)
            print ("Kubernetes deploy pod failed: " + e.message)
            return -1
        return 0

    def delete_pod(self, pod_info):  # 删除pod
        try:
            pykube.Pod(api=self.api, obj=pod_info).delete()
        except KubernetesError as e:
            # LOG.error("Kubernetes delete pod failed: " + e.message)
            print ("Kubernetes delete pod failed: " + e.message)
            return -1
        return 0

    def deploy_ds(self, ds_info):  # 部署daemonsets
        try:
            pykube.DaemonSet(api=self.api, obj=ds_info).create()
        except KubernetesError as e:
            # LOG.error("Kubernetes deploy daemonsets failed: " + e.message)
            print("Kubernetes deploy daemonsets failed: " + e.message)
            return -1
        return 0

    def delete_ds(self, ds_info):  # 删除daemonsets
        try:
            pykube.DaemonSet(api=self.api, obj=ds_info).delete()
        except KubernetesError as e:
            # LOG.error("Kubernetes delete daemonsets failed: " + e.message)
            print ("Kubernetes delete daemonsets failed: " + e.message)
        return 0

    def put_ds_info(self, ds_info):  # 修改ds信息
        try:
            pykube.DaemonSet(api=self.api, obj=ds_info).put()
        except KubernetesError as e:
            # LOG.error("Kubernetes put ds info failed: " + e.message)
            print ("Kubernetes put node failed: " + e.message)
            return -1
        return 0

    def get_ds_by_name(self, name=None):  # 根据 name获取ds info
        try:
            ds = pykube.DaemonSet.objects(self.api).get_by_name(name)
            return ds.obj
        except KubernetesError as e:
            # LOG.error("Kubernetes get_node_by_name failed: " + e.message)
            return -1

    def watch_pod_event(self, pod_info):  # 根据labels 监控pod信息 pod_info为Noen 监控所有 pod
        try:
            while True:
                wq = pykube.Pod.objects(self.api).filter(namespace=all_, selector=pod_info).watch(since=now)
                status = dict()  # 用于存放创建pod的状态
                rs = 0
                print '------------------------'
                for e in wq.object_stream():  # 开启查询 并通知
                    print '------------------------'
                    print e[0], e[1].name, e[1].obj
                    if 'labels' in e[1].obj['metadata'].keys():
                        labels = e[1].obj['metadata']['labels']
                        if 'rc_name' in labels.keys():
                            rc_name = labels['rc_name']
                            if rc_name is not None and len(rc_name) > 0:
                                rs = self.__notify_rc_changed(rc_name=rc_name)

                        # 当pod 被删除的时候 可能由于删除变化过快 导致无法及时捕捉到pod变化信息进而无法及时通知
                        if e[0] == constant.WATCH_EVENT_DELETED :
                            if 'rc_name' in labels.keys():
                                pods = EndPointResponse()
                                pods.container_name = labels['rc_name']
                                pods.service_id = labels['service_id']

                                end_pod = self.__analyze_pod_info(e[1].obj)
                                pods.endpoints.append(end_pod)
                                #  单独通知
                                # self.lifecycle_service.notify_lifecycle_service(pods)
                                # self.net_service.notify_net_service(pods)
                                # self.router_service.notify_router_service(pods)
        except Exception as e:
            #LOG.error('watch kubernetes error :'+e.message)
            print('watch  error :'+e)
            self.watch_pod_event(pod_info)

    def __notify_rc_changed(self, rc_name):  # 获取rc_name下所有pod信息 然后通知其他模块　
        try:
            endpoints = self.__get_endpoints(rc_name)
            if endpoints != -1:
                endpoints_dict = dict()
                endpoints_dict = dict()
                endpoints_dict[rc_name] = endpoints
                ##################################
                self.__saver.save_endpoint(rc_name, endpoints)
                print endpoints_dict
                # self.lifecycle_service.notify_lifecycle_service(endpoints)
                # self.net_service.notify_net_service(endpoints)
                # self.router_service.notify_router_service(endpoints)
                return 0
            else:
                return -1

        except Exception as e:
            #LOG.error("Kubernetes notify failed: " + e.message)
            print ("Kubernetes notify failed: " + e.message)

    def __get_endpoints(self, rc_name):
        if rc_name is None or len(rc_name) == 0:
            return -1
        labels = {
            'rc_name': rc_name
        }
        pods_list = self.get_pods_by_selectors(selectors=labels)
        if pods_list == -1 or pods_list is None or len(pods_list) == 0:  # 获取pod 列表空 返回-1
            return -1
        pods = EndPointResponse()
        pods.container_name = rc_name
        for pod in pods_list:
            pods.service_id = pod['metadata']['labels']['service_id']
            end_pod = self.__analyze_pod_info(pod)
            pods.endpoints.append(end_pod)

        return pods

    def __analyze_pod_info(self, pod):
        end_pod = EndPointDetailResponse()
        end_pod.instance_name = pod['metadata']['name']
        if 'hostIP' in pod['status'].keys():
            end_pod.host_ip = pod['status']['hostIP']

        # 获取pod 状态
        if pod['status']['phase'] == 'Pending' and 'containerStatuses' not in pod['status'].keys():
            if 'reason' in pod['status'].keys():
                end_pod.status = pod['status']['reason']
            else:
                end_pod.status = 'Pending'
        elif 'waiting' in pod['status']['containerStatuses'][0]['state'].keys():
            end_pod.status = pod['status']['containerStatuses'][0]['state']['waiting']['reason']
        elif 'running' in pod['status']['containerStatuses'][0]['state'].keys():
            end_pod.status = 'Running'
        elif 'terminated' in pod['status']['containerStatuses'][0]['state'].keys():
            if 'reason' in pod['status']['containerStatuses'][0]['state']['terminated'].keys():
                end_pod.status = pod['status']['containerStatuses'][0]['state']['terminated']['reason']
            else:
                end_pod.status = 'Terminating'
        else:
            end_pod.status = 'Terminating'

        # UTC时间转换
        pod_create_utc_time = pod['metadata']['creationTimestamp']
        pod_create_local_time = time_utils.utc2local(pod_create_utc_time)
        # now_local_time = datetime.datetime.fromtimestamp(time.time())
        # end_pod_age = time_utils.get_time_delta(pod_create_local_time, now_local_time)
        # 为pod的创建时间
        end_pod.age = pod_create_local_time.strftime('%Y-%m-%d %H:%M:%S')

        pod_Ip = IPPort()
        if 'podIP' in pod['status'].keys():
            pod_Ip.ip = pod['status']['podIP']
        end_pod.instance_ips.append(pod_Ip)
        # LOG.info('end_pod status :'+end_pod.status)
        print end_pod.status

        return end_pod