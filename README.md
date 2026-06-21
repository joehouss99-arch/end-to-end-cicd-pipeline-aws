# End-to-End CI/CD Pipeline on AWS

A fully automated CI/CD pipeline that takes a Java web application from a Git commit all the way to a live deployment — with infrastructure provisioned as code, artifacts versioned in a repository, a manual approval gate before release, monitoring, and team notifications.

The application itself is a **Netflix-themed demo app** used purely as a deployment payload. The focus of this project is the **pipeline and the infrastructure around it**, not the app.

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| Infrastructure as Code | Terraform (Terraform Cloud / HCP) |
| Cloud | AWS EC2 |
| CI/CD | Jenkins (declarative pipeline) |
| Build | Maven |
| Artifact Repository | Sonatype Nexus 3 |
| Deployment Target | Apache Tomcat 9 |
| Monitoring | Prometheus + Grafana (Node Exporter) |
| Notifications | Slack |

---

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub Repo]
    GH --> JK[Jenkins<br/>Pipeline]

    subgraph Pipeline Stages
        JK --> B[Build<br/>mvn compile]
        B --> T[Test<br/>mvn test]
        T --> SQ[SonarQube<br/>quality gate]
        SQ --> PKG[Package<br/>mvn package]
        PKG --> NX[(Nexus<br/>artifact repo)]
        NX --> GATE{Manual<br/>Approval}
        GATE -->|yes| DEP[Deploy to Tomcat]
    end

    DEP --> TC1[Tomcat Server 1]
    DEP --> TC2[Tomcat Server 2]

    TC1 --> MON[Prometheus + Grafana]
    TC2 --> MON
    JK -->|build status| SL[Slack #devops-team]

    classDef infra fill:#e8f4ff,stroke:#0366d6;
    class TC1,TC2,NX,MON infra;
```

All servers run on dedicated AWS EC2 instances provisioned by a single Terraform configuration.

| Instance | Role |
|----------|------|
| `jenkins` | CI/CD orchestration |
| `nexus` | Artifact repository |
| `tomcat-1` | Application server (worker-1) |
| `tomcat-2` | Application server (worker-2) |
| `monitoring` | Prometheus + Grafana |

---

## Pipeline Flow

The pipeline is defined as code in the [`Jenkinsfile`](./Jenkinsfile). Stages run in order:

1. **Checkout** — pulls the selected branch (parameterized) from GitHub
2. **Build** — `mvn compile`
3. **Test** — `mvn test`
4. **SonarQube** — code quality gate stage
5. **Artifact** — `mvn clean package` produces a versioned `.war`
6. **Nexus** — uploads the artifact to the Nexus repository
7. **Deploy** — waits for manual approval, then deploys to Tomcat
8. **Post** — sends the build result to Slack on every run

---

## Walkthrough

### 1. Provision infrastructure with Terraform

Terraform plans and creates the five EC2 instances. The run is managed in Terraform Cloud, giving a clean plan → apply workflow with remote state.

![Terraform plan — 5 resources to create](screenshots/01-terraform-plan.png)

![Terraform apply — 5 resources created](screenshots/02-terraform-apply.png)

The five instances come up and pass their health checks in the AWS console:

![AWS EC2 — 5 instances running](screenshots/03-ec2-instances.png)

### 2. Trigger a parameterized build

The pipeline is parameterized so any branch can be built on demand.

![Jenkins build with parameters — branch selection](screenshots/04-jenkins-build-parameters.png)

### 3. Run the pipeline

All stages execute end to end in Jenkins.

![Jenkins stage view — all stages passing](screenshots/05-jenkins-stage-view.png)

Before anything is deployed, the pipeline pauses for a human approval gate:

![Jenkins manual approval gate](screenshots/06-jenkins-approval-gate.png)

### 4. Store the artifact in Nexus

The packaged `.war` (with its checksums) is uploaded to the Nexus repository as a versioned artifact.

![Nexus repository — versioned artifact](screenshots/07-nexus-artifact.png)

### 5. Deploy to Tomcat

After approval, the artifact is deployed to Tomcat and shows up in the Web Application Manager.

![Tomcat Web Application Manager](screenshots/08-tomcat-manager.png)

The demo app is then live and serving traffic:

![Deployed demo application](screenshots/09-app-deployed.png)

### 6. Monitor the fleet

The monitoring server scrapes both Tomcat worker nodes (configured as `worker-1` and `worker-2`):

![Prometheus targets — worker nodes](screenshots/10-prometheus-targets.png)

Grafana visualizes CPU, memory, disk, and uptime across the fleet using the Node Exporter dashboard:

![Grafana Node Exporter dashboard](screenshots/11-grafana-dashboard.png)

### 7. Notify the team

Every build posts its result to Slack, success or failure, with a link back to the Jenkins job.

![Slack build notifications](screenshots/12-slack-notification.png)

---

## What I Built

- Provisioned a 5-node AWS environment entirely with **Terraform** (Infrastructure as Code, remote state in Terraform Cloud)
- Wrote a multi-stage **declarative Jenkins pipeline** with parameterized branch builds
- Integrated **Nexus** for versioned artifact storage
- Added a **manual approval gate** so nothing deploys without a human in the loop
- Automated deployment to **Tomcat**
- Stood up **Prometheus + Grafana** monitoring across the worker nodes
- Wired up **Slack notifications** for build feedback

---

## Roadmap

- [ ] Replace the placeholder SonarQube stage with a real static analysis scan and quality gate
- [ ] Containerize the application with Docker
- [ ] Add a Kubernetes deployment target

---

## Credits

The demo application and base pipeline reference come from the open-source DevOps learning project by [RAHAMSHAIK007](https://github.com/RAHAMSHAIK007/jenkins-java-project). The infrastructure provisioning, pipeline configuration, artifact/repository setup, monitoring, and notification wiring in this repository are my own implementation.
