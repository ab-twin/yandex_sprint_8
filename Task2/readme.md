# Динамическое масштабирование контейнеров

## Часть 1. Динамическая маршрутизация на основании показателей утилизации памяти

### Подготовка кластера

```
minikube start --driver=docker --cpus=2 --memory=4096
```
```
minikube status
```
```
minikube addons enable metrics-server
```

### Применение манифестов

[service.yaml](1%2Fservice.yaml)

[hpa.yaml](1%2Fhpa.yaml)

[deployment.yaml](1%2Fdeployment.yaml)

```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

![minicube-start.png](img%2Fminicube-start.png)

###  Проброс порта

```
minikube service testapp-service --url
```

![port.png](img%2Fport.png)

### Запуск Locust-скрипта

[locustfile.py](1%2Flocustfile.py)

```
locust
```

### Мониторинг и демонстрация работы

**Вывод locust :**

[locust](http://localhost:8089)

![locust.png](img%2Flocust.png)

```
kubectl get pods -w
```

![pods.png](img%2Fpods.png)

```
kubectl get hpa -w
```

![hpa.png](img%2Fhpa.png)

```
minikube dashboard
```

![minicube-dashboard-upscale.png](img%2Fminicube-dashboard-upscale.png)

## Часть 2. Динамическая маршрутизация на основании показателей количества запросов в секунду

### Установка Prometheus в кластер

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```
```
helm repo update
```
```
kubectl create namespace monitoring
```

# Установка kube-prometheus-stack

```
helm install prometheus prometheus-community/kube-prometheus-stack `
  --namespace monitoring `
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false `
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false
```

### Доступ к Prometheus Web UI

```
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```

### Применение обновлённого манифеста

[deployment.yaml](2%2Fdeployment.yaml)

```
kubectl apply -f ../2/deployment.yaml
```

### Проверка метрик в Prometheus

[Prometheus Web UI](http://localhost:9090/targets)

![prometeus-target.png](img%2Fprometeus-target.png)

### Установка Prometheus Adapter

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```
```
helm install prometheus-adapter prometheus-community/prometheus-adapter `
  --namespace monitoring `
  --set prometheus.url=http://prometheus-kube-prometheus-prometheus.monitoring:9090 `
  --set rules.default=false `
  --set rules.custom=[]
```

### Прмименение HPA на основе RPC


[hpa.yaml](2%2Fhpa.yaml)

```
kubectl apply -f ./2/hpa.yaml
```

### Запуск Locust-скрипта

```
locust
```

[locust](http://localhost:8089)