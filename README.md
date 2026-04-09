# Часть 1

## Запуск кластера

```bash
minikube start --driver=docker
```
<img width="974" height="505" alt="image" src="https://github.com/user-attachments/assets/9c803916-6b35-4a70-8036-0105b4d6fcd7" />

## Проверка статуса кластера:

```bash
kubectl get nodes
```

<img width="719" height="125" alt="image" src="https://github.com/user-attachments/assets/dc7c4985-839e-4fa5-9418-9f4311b023bb" />


Создание директории под манифесты:

```bash
mkdir k8s-manifests
cd k8s-manifests
```

Конфигурация:
В ней будут 3 отдельных ресурса. 
ConfigMap - хранилище настроек;
Deployment - развёртывание. Можно указать число реплик (replicas: 2), нужно для обеспечения отказоустойчивости.  
selector и labels (app: hello-k8s) - это метки, с помощью которых Deployment понимает, какими именно подами управляет.   
image: nginx:alpine: какой веб-сервер и в какой версии используем.   
env (переменные окружения):  
```bash
env:
- name: APP_MSG
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: message
```
Мы берем значение из ConfigMap и записываем его внутрь контейнера в переменную APP_MSG. Теперь приложение внутри может прочитать эту фразу.

(--- - отделение разных сервисов)

Конфигурация целиком: 

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  message: "Hello from Kubernetes!"

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 2 
  selector:
    matchLabels:
      app: hello-k8s
  template:
    metadata:
      labels:
        app: hello-k8s
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        env:
        - name: APP_MSG
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: message

---
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  type: NodePort 
  selector:
    app: hello-k8s
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Разворачиваем сервис на кластере Kubernetes (Kubernetes прочитал файл и создал три разных ресурса):

```bash
kubectl apply -f app.yaml
```
<img width="527" height="144" alt="image" src="https://github.com/user-attachments/assets/8071557e-cc7b-4036-b514-1ec893fd4188" />

Проброс тоннеля:

```bash
minikube service app-service
```
<img width="974" height="504" alt="image" src="https://github.com/user-attachments/assets/c0f0b53a-b31c-4b7c-8c88-1a266d15aef1" />
<img width="974" height="295" alt="image" src="https://github.com/user-attachments/assets/1e46f625-9032-4995-bd97-ee783bfbbe03" />

Посмотрим на список запущенных подов и их состояние:
```bash
kubectl get pods
```
(их 2, потому что в конфигурации указывали replicas: 2)
<img width="899" height="163" alt="image" src="https://github.com/user-attachments/assets/ea7436a8-89db-49cb-9431-262f0d990d38" />

Выбираем любой:
```bash
$ kubectl exec -it my-app-7bf6dfcb98-7hm4p -- env | grep APP_MSG
```
И получаем ту самую фразу, которую прописали в конфиге:
<img width="974" height="81" alt="image" src="https://github.com/user-attachments/assets/80d434d6-e924-4a02-a610-979ca65a68c4" />

# Часть 2

Автоматическая генерация правильной структуры файлов и папок для нового Helm-чарта:

```bash
helm create giraffe-app
```
<img width="614" height="92" alt="image" src="https://github.com/user-attachments/assets/d5a3a311-3c99-4f0d-af9a-c25e57f1702c" />

Удаляем старые шаблоны, чтобы сделать свои:
```bash
rm -rf templates/*
```

templates/configmap.yaml
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-config
data:
  message: {{ .Values.message | quote }}
```

templates/deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deploy
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
      - name: nginx
        image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        ports:
        - containerPort: 80
        env:
        - name: APP_MSG
          valueFrom:
            configMapKeyRef:
              name: {{ .Release.Name }}-config
              key: message
```

templates/service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-service
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - port: 80
      targetPort: 80
      nodePort: {{ .Values.service.nodePort }}
```

values.yaml
```yaml
image:
  repository: nginx
  tag: alpine

message: "Hello! I am from Helm Chart"

service:
  type: NodePort
  nodePort: 30081
```

Установка чарта в кластер:

```bash
helm install giraffe-release .
```
<img width="586" height="211" alt="image" src="https://github.com/user-attachments/assets/b80769b8-3f6d-4dd7-8cd6-679ac367ad7e" />

Смотрим список релизов, установленных с помощью Helm.
kubectl get all показывает, запущены ли поды, созданы ли сервисы и соответствуют ли их имена релизу:
```bash
helm list 
kubectl get all
```
<img width="974" height="222" alt="image" src="https://github.com/user-attachments/assets/f4c616c4-9aec-4200-a86c-b167e56fd4a6" />

Если выбрать какой-нибудь из двух релизов с жирафом, то можно найти ту самую фразу из конфига:
```bash
kubectl exec -it giraffe-release-deploy-5647b9b5b6-4j8mg -- env | grep APP_MSG
```
<img width="974" height="77" alt="image" src="https://github.com/user-attachments/assets/d8258ced-0bbb-4dda-a3c9-3bb235fcfdef" />

Новая конфигурация отличается от старой наличием:
1. Параметризации   
было: replicas: 2 — всегда только две копии  
стало: replicas: {{ .Values.replicaCount }} — теперь количество копий берется из файла values.yaml  
было: image: nginx:alpine  
стало: image: {{ .Values.image.repository }}:{{ .Values.image.tag }}   
2. Привязки к релизу  
В первой части всё называлось my-app. При запуске второй копию того же приложения возникал бы конфликт имен.  
стало: name: {{ .Release.Name }}-deploy (теперь имя ресурса зависит от того, что мы напишем в команде helm install)  
3. Автоматизации вывода сообщения  
В первой конфигурации Nginx запускался и показывал стандартную страницу "Welcome to nginx".  
Теперь при старте контейнера блоки command и args берут текст из конфига ({{ .Values.message }}) и записывают его в файл index.html внутри контейнера.  

Теперь 4 реплики (replicaCount: 4) и другой message (Helm Upgrade was successful! There are now 4 replicas!):

templates/deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-deploy
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
      - name: nginx
        image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        ports:
        - containerPort: 80
        env:
        - name: APP_MSG
          valueFrom:
            configMapKeyRef:
              name: {{ .Release.Name }}-config
              key: message
        command: ["/bin/sh", "-c"]
        args:
          - echo "<h1>{{ .Values.message }}</h1>" > /usr/share/nginx/html/index.html && nginx -g 'daemon off;'
```

values.yaml
```yaml
replicaCount: 4

image:
  repository: nginx
  tag: alpine

message: "Helm Upgrade was successful! There are now 4 replicas!"

service:
  type: NodePort
  nodePort: 30081
```

Обновление giraffe-release с новыми настройками из текущей папки:
```bash
helm upgrade giraffe-release .
```

Видим, что это уже 2-я ревизия:
<img width="642" height="92" alt="image" src="https://github.com/user-attachments/assets/2e1a0010-3880-40db-b505-17f0ef0a2d1e" />

Если теперь выполним команду
```bash
kubectl get pods
```
то увидим 4 реплики
<img width="974" height="205" alt="image" src="https://github.com/user-attachments/assets/35f2832f-6c7f-453e-8d83-0be6a92787e3" />
Значит, апгрейд удался.

# Почему использовать хелм удобнее чем классический деплой через кубернетес манифесты:

1.	Шаблонизация и повторное использование. В обычных манифестах мы жестко прописываем имена, а в Helm можно пользоваться переменными ({{ .Values... }}). Это позволяет при необходимости запустить много копий приложения (в разных средах, dev, test, prod) или просто оперативно изменить настройки переменной, а не руками искать по манифестам все места, которые надо изменить.
2.	Версионность и откаты. Если после upgrade всё сломалось, можно командой helm rollback giraffe-release 1 вернуть всю систему к предыдущему состоянию. Kubernetes манифесты сами по себе так не умеют.
3.	Атомарность деплоя. Helm воспринимает набор из ConfigMap, Deployment и Service как один "релиз", а в Helm можно удалить всё приложение целиком одной командой helm uninstall.


