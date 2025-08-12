# Passo a passo para rodar o projeto

## 1. Primeiro inicie o Minikube com os seguintes comandos

`minikube start`

No linux:
`eval $(minikube docker-env)`

No powershell:
`minikube -p minikube docker-env | Invoke-Expression`

`docker build -t apache-custom:v2 -f ./.composes/apache/Dockerfile-apache ./.composes/apache`
`docker build -t nginx-custom:v2 -f ./.composes/nginx/Dockerfile-nginx ./.composes/nginx`

`minikube kubectl -- apply -f ./apache-deployment.yaml`

`minikube kubectl -- apply -f ./nginx-deployment.yaml`

`minikube kubectl -- get pods`

`minikube kubectl -- get services`

`minikube service apache-service --url`

`minikube service nginx-service --url`


Para parar o minikube rode:
`
minikube stop
`