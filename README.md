# Multi-cloud ride booking (EKS + AKS)

**A ride-booking app split across two clouds.** The Spring Boot API runs on **Amazon EKS** with MySQL on RDS. The React frontend runs on **Azure AKS**. Both are provisioned with Terraform and delivered by Jenkins pipelines with Helm. Load testing, autoscaling and observability are part of the build.

> Built for Northeastern University's DevOps course (Spring 2021). Organization with the original course repos: [DevOps-Spring2021](https://github.com/DevOps-Spring2021). The name "Uber" is only the course project's codename; this is not affiliated with Uber Technologies.

## What the app does

Users sign up and log in (JWT), search places with Google Places autocomplete, and book seats on shuttle routes. Fares are calculated from the trip distance, which comes from the Google Distance Matrix API via the backend's Maps proxy. The backend checks seat availability and tracks each ride through booking, completion, cancellation and feedback.

| Part | Highlights |
| --- | --- |
| [`BackEnd`](BackEnd) | Java · Spring Boot · Spring Security with JWT · JPA/MySQL · REST APIs for users (`/v1/users`), routes (`/bus`), rides (`/rides`) and a Maps proxy (`/maps`) · Prometheus metrics · `/health` probes |
| [`Frontend`](Frontend) | React · Google Maps with directions · booking, ride history and feedback views |

## Infrastructure and delivery

```mermaid
flowchart LR
    dev(["Developer"]) -->|push| gh["GitHub"]
    gh --> jenkins["Jenkins<br/>(provisioned with Ansible)"]
    jenkins -->|"build and push images"| hub[("Docker Hub")]
    jenkins -->|"helm upgrade backend"| be
    jenkins -->|"helm upgrade frontend<br/>(with backend load balancer URL)"| fe

    subgraph aws["AWS (Terraform)"]
        subgraph eks["EKS cluster"]
            be["Backend: Spring Boot API<br/>JWT auth, HPA, probes"]
            obs["Prometheus + Grafana<br/>EFK logging"]
        end
        lb["Load balancer"] --> be
        be --> rds[("RDS MySQL, encrypted")]
        asg["Worker-node Auto Scaling group<br/>CloudWatch CPU alarms"] -.- eks
    end

    subgraph azure["Azure (Terraform)"]
        subgraph aks["AKS cluster"]
            fe["Frontend: React app<br/>HPA, probes"]
        end
    end

    user(["User's browser"]) -->|"loads app"| fe
    user -->|"REST API calls"| lb
    be -->|"Places, Distance Matrix"| gmaps[["Google Maps Platform"]]
    user -->|"map, directions"| gmaps
    be -.->|"metrics, logs"| obs
```

| Area | Implementation |
| --- | --- |
| AWS | [`Infrastructure/EKS_Infrastructure`](Infrastructure/EKS_Infrastructure): Terraform for VPC, EKS control plane, worker-node Auto Scaling group with CloudWatch CPU alarms for scale-out/in, and encrypted MySQL on RDS |
| Azure | [`Infrastructure/AKS_Infrastructure`](Infrastructure/AKS_Infrastructure): Terraform for the AKS cluster that serves the frontend |
| CI/CD | [`Jenkins`](Jenkins) server provisioned with Ansible. Per-app Jenkinsfiles build and push Docker images, then `helm upgrade` into the right cloud. The frontend pipeline discovers the backend's AWS load balancer and wires it in. |
| Kubernetes | Helm charts per app: rolling updates, readiness/liveness probes, HorizontalPodAutoscaler |
| Observability | [`App-prereq-helm-chart`](App-prereq-helm-chart): Prometheus and Grafana for metrics, EFK (Elasticsearch, Fluentd, Kibana) for logs |
| Load testing | JMeter test plan in [`Infrastructure/LoadTesting`](Infrastructure/LoadTesting) |

## Running it

Each folder has its own README. Order of operations:

1. [`Infrastructure`](Infrastructure): create the EKS cluster and RDS on AWS, and the AKS cluster on Azure, with Terraform.
2. [`Jenkins`](Jenkins): set up the Jenkins server.
3. [`BackEnd`](BackEnd), then [`Frontend`](Frontend): deployed by their Jenkins pipelines with Helm.
4. [`App-prereq-helm-chart`](App-prereq-helm-chart): install Prometheus, Grafana and EFK.

### Configuration and secrets

No credentials are committed. Jenkins injects them from its credential store at deploy time:

| Jenkins credential ID | Used for | Reaches the app as |
| --- | --- | --- |
| `rdsCred` (username/password) | MySQL login | `DBusername`, `DBpassword` from a Kubernetes Secret |
| `googleMapsApiKey` (secret text) | Places, Distance Matrix and the browser map | `GOOGLE_MAPS_API_KEY` (backend Secret) and `REACT_APP_GOOGLE_MAPS_API_KEY` (frontend) |
| `jwtSecret` (secret text) | Signing login tokens | `JWT_SECRET` from a Kubernetes Secret |

The browser loads the Maps key, so it is public by nature. Restrict it to your domain (HTTP referrers) and to the Maps JavaScript API in Google Cloud. Give the backend its own key, restricted to the Places and Distance Matrix APIs.

For local frontend development, put `REACT_APP_GOOGLE_MAPS_API_KEY=...` in `Frontend/.env.local` (git-ignored).

## Tech stack

Java · Spring Boot · Spring Security (JWT) · React · MySQL (Amazon RDS) · Docker · Kubernetes (EKS, AKS) · Helm · Terraform · Ansible · Jenkins · Prometheus · Grafana · EFK · JMeter · AWS · Azure · Google Maps Platform

## License

[MIT](LICENSE)
