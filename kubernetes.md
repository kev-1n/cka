# Kubernets

## Control Plane

Los componentes del plano de control realizan decisiones globales acerca del cluster

### Kube API Server

Expone la API de Kubernetes, se trata del front end que recibe las peticiones
y actualiza acordemente el estado en etcd

### ETCD

Etc es una base de datos que guarda el estado deseado y el estado actual, cuando
se aplica un YAML, se activa una cadena de eventos llamada bucle de reconciliacion,
que consiste en que diferentes componentes del cluster se encargan de que el estado
actual y el estado deseado coincidan
[Estrategia de backup](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster)

### Kube-scheduler

Componente del control de plano que esta pendiente de los pods que no tienen
asignado un nodo y los asigna a un nodo, para decidirlo tiene varios factores en
cuenta como hardware/software/políticas, afinidad y anti-afinidad, localización
de datos dependientes, entre otros.

### kube-control-manager

Componente del plano de control que ejecuta los controladores de k8s
Logicamente cada controlador es un proceso separado, pero para reducir complejidad
todos se compilan en un solo binario y corren un solo proceso
Hay varios tipos de controladores, ejemplos:

* Node controller: Responsable por detectar y reesponder cuando se cae un nodo
* Job controller: Busca objetos Job que representan una tarea puntual que se
  debe ejecutar y entonces crea un Pod para ejecutar estas tareas
* EndpointSlice controller: Puebla un objeto EndpointSlice(que conecta servicios
  y pods)
* ServiceAccontController: Crea cuentas de servicio por defecto en los nuevos
  namespaces

### cloud-control-manager

Compoinente del control de plano que maneja cloud-specific logica de control.
Este controlador te deja conectar tu clustes en la API de tu proveedor cloud y separa
los componentes que interactua con esa cloud platform de los componentes que solo
interactuan con tu cluster.
No aplica para K8S Local

## Node components

Los Node components se ejutan en todos los nodos, mateniendo pods corriendo y
proveyendo el runtime del ambiente de k8s

### kubelet

Agente que corre en cada nodo del cluster, se asegura que los conteiners esten
corriendo en un Pod
Kubelet toma un conjunto de PodSpecs y se asegura que los contenedores descritos
en esos PodSpecs esten corriendo y saludables

### kube-proxy (Opcional)

Es un proxy de red que corre en cada nodo del cluster, implementando parte del
concepto de servicios de kubernetes

Kube-proxy mantiene reglas de red en los nodos. Estas reglas de red permiten la
comunicacion de red hacia los Pods desde sesiones dentro o afuera del cluster

Si usas un plugin de red que implementa redireccion de packetes para servicios,
y tiene un comportamiento equivalente a kube-proxy, entonces este ultimo no es
necesario

### Container runtime

Componente fundamental que permite a kubernetes correr conetenedores eficientemente,
Es el responsable de la ejecucion y ciclo de vida de contenedores dentro del
ambiente de k8s

Soporta container runtimes como containerd, CRI-O y otras implementaciones de K8S CRI

## Addons

Addons usa recursos K8S (DaemonSet, Deployment, etc) para implementar funcionalidades
de cluster. Ya que estan proveyendo funcionalidades a nivel de cluster, los recursos de
addons que permitan namespaces deben ir en 'kube-system' namespace

### DNS

Es un servidor DNS que sirve registros DNS para los servicios K8S

### Web UI (Dashboard)

Dashboard es una UI de proposito general para clusters de K8S, Permite a los usuarios
administrar y hacer Troubleshooting en aplicacions que corren dentro del cluster
asi como del cluster mismo

### Container resource monitoring

Registra metricas time-series genericas acerca de los contenedores en una base de
datos central, y provee una UI para buscar esos datos



## Entender los objetos en K8S


