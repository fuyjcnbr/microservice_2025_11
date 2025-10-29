
### Запускаем minikube, добавляем ingress и проверяем, что он запущен

```commandline
minikube start --driver=docker
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```


### Запускаем deployment и ждём, когда запустятся образы

```commandline
kubectl apply -f deployment.yaml 
kubectl get po -A
```

### Даём доступ анонимному пользователю, запускаем и проверяем service

```commandline
kubectl create clusterrolebinding cluster-system-anonymous --clusterrole=cluster-admin --user=system:anonymous
kubectl apply -f service.yaml
kubectl get service
```

### Получаем адрес кластера k8s

```commandline
kubectl cluster-info
```

### Проверяем доступность нашего сервиса по адресу кластера k8s

```commandline
https://192.168.49.2:8443/api/v1/namespaces/default/services/kuber-service2:80/proxy/health
```

должен быть ответ {"status":"ok"}


### Запускаем ingress и ждём, когда появится ip адрес

```commandline
kubectl apply -f ingress.yaml
kubectl get ingress
```

### Проверяем доступность нашего сервиса по имени хоста и прописанным в ingress'е путям

```commandline
curl --resolve "arch.homework:80:$( minikube ip )" -i http://arch.homework/health
```

должен быть ответ {"status":"ok"}


```commandline
curl --resolve "arch.homework:80:$( minikube ip )" -i http://arch.homework/otusapp/lala/health
```

должен быть ответ {"status":"ok"}

