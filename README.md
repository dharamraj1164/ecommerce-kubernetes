\# E-Commerce Application Deployment on Kubernetes



\## Project Overview

This project demonstrates the deployment of an E-commerce application architecture using Kubernetes and NGINX.



The project includes frontend and backend deployments with Kubernetes Services for networking and communication.



\## Architecture



```text

&#x20;                Browser

&#x20;                   |

&#x20;                   v

&#x20;         Frontend NodePort Service

&#x20;                Port 30080

&#x20;                   |

&#x20;                   v

&#x20;            Frontend Pods

&#x20;             NGINX :80

&#x20;             3 Replicas

&#x20;                   |

&#x20;                   v

&#x20;         Backend ClusterIP Service

&#x20;                Port 80

&#x20;                   |

&#x20;                   v

&#x20;             Backend Pods

&#x20;             NGINX :80

&#x20;             3 Replicas

```



\## Technologies Used

\- Kubernetes

\- Docker

\- NGINX

\- YAML

\- Git

\- GitHub

\- PowerShell



\## Kubernetes Resources



| Resource | Configuration |

|---|---|

| Namespace | ecommerce |

| Frontend Deployment | 3 Replicas |

| Backend Deployment | 3 Replicas |

| Frontend Service | NodePort |

| Backend Service | ClusterIP |

| NodePort | 30080 |

| Container Port | 80 |



\## Project Structure



\- backend.yaml

\- backend-service.yaml

\- frontend.yaml

\- frontend-service.yaml



\## Deployment Instructions



\### 1. Create Namespace



```bash

kubectl create namespace ecommerce

```



\### 2. Deploy Backend



```bash

kubectl apply -f backend.yaml

kubectl apply -f backend-service.yaml

```



\### 3. Deploy Frontend



```bash

kubectl apply -f frontend.yaml

kubectl apply -f frontend-service.yaml

```



\### 4. Verify Resources



```bash

kubectl get all -n ecommerce

```



\### 5. Access Frontend



```bash

kubectl port-forward service/frontend-service 8080:80 -n ecommerce

```



Open http://localhost:8080



\## Scaling



Scale frontend to five replicas:



```bash

kubectl scale deployment frontend --replicas=5 -n ecommerce

```



Scale back to three:



```bash

kubectl scale deployment frontend --replicas=3 -n ecommerce

```



\## Rolling Updates



```bash

kubectl set image deployment/frontend frontend=nginx:1.28 -n ecommerce

kubectl rollout status deployment/frontend -n ecommerce

```



\## Learning Outcomes



1\. Kubernetes Deployments

2\. ReplicaSets and Pods

3\. ClusterIP Services

4\. NodePort Services

5\. Service Discovery

6\. Manual Scaling

7\. Rolling Updates



\## Author

Dharam Raj



\*\*Project:\*\* E-Commerce Kubernetes Deployment

