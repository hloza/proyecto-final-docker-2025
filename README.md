# Mi App Votación - Guía de Despliegue

## Descripción
Sistema de votación distribuido basado en microservicios. Permite a los usuarios emitir votos en tiempo real y visualizar resultados instantáneamente.

## Componentes
- Frontend de Votación (Python/Flask) - Puerto 8080
- Visor de Resultados (Node.js) - Puerto 8081
- Procesador de Votos (.NET Worker)
- Redis - Cola de mensajes
- PostgreSQL - Base de datos persistente

## Requisitos Previos
```bash
docker --version          # Verificar Docker instalado
docker-compose --version  # Verificar Docker Compose
kind --version            # Verificar KIND (solo para Kubernetes)
kubectl version --client  # Verificar kubectl (solo para Kubernetes)
```

## Despliegue con Docker Compose

### Construcción y ejecución
```bash
cd mi-app-votacion
docker-compose build
docker-compose up -d
```

### Verificar estado
```bash
docker-compose ps
docker-compose logs -f
```

### Acceso a la aplicación
Votar: http://localhost:8080  
Resultados: http://localhost:8081

### Detener servicios
```bash
docker-compose down
```

Para eliminar también los datos persistentes:
```bash
docker-compose down -v
```

## Despliegue con Docker Swarm

### Inicializar y desplegar
```bash
docker swarm init
docker stack deploy -c docker-stack.yml miapp-votacion
```

### Verificar servicios
```bash
docker stack services miapp-votacion
docker service ls
```

### Escalar servicios
```bash
docker service scale miapp-votacion_frontend-voto=3
```

### Acceso a la aplicación
Votar: http://localhost:8080  
Resultados: http://localhost:8081

### Eliminar stack
```bash
docker stack rm miapp-votacion
```

### Salir de Swarm (opcional)
```bash
docker swarm leave --force
```

## Despliegue con Kubernetes (KIND)

### Crear clúster
```bash
kind create cluster --config kind-config.yaml
kubectl cluster-info
```

### Cargar imágenes en KIND
```bash
kind load docker-image miapp/frontend-voto:v1 --name miapp-cluster
kind load docker-image miapp/frontend-voto:v2 --name miapp-cluster
kind load docker-image miapp/resultados-voto:v1 --name miapp-cluster
kind load docker-image miapp/procesador-votos:v1 --name miapp-cluster
```

### Aplicar manifiestos
```bash
kubectl apply -f k8s-manifiestos/
```

### Verificar despliegue
```bash
kubectl get all -n miapp-votacion
kubectl get pods -n miapp-votacion
kubectl get services -n miapp-votacion
```

### Acceso a la aplicación
Votar: http://localhost:8080  
Resultados: http://localhost:8081

### Escalar deployments
```bash
kubectl scale deployment frontend-voto-v1 --replicas=3 -n miapp-votacion
```

### Eliminar clúster
```bash
kind delete cluster --name miapp-cluster
```
