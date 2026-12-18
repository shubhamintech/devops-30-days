<h1 align="center">DevOps 30 Days</h1>

<p align="center">
  A hands-on, 30-day challenge to switch into DevOps while working full time.<br/>
  Every day: learn, build, document, push.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
</p>

<!-- PROGRESS-START -->
<p align="center">
  <img src="https://img.shields.io/badge/Progress-1%2F30%20days-blue?style=for-the-badge" />
</p>

<p align="center"><code>█░░░░░░░░░░░░░░░░░░░ 3%</code></p>
<!-- PROGRESS-END -->

---

## About me

Working professional switching to DevOps. Started **18 Dec 2026**, finishing **16 Jan 2027**.
I learn in public: every lab, command and mistake is in this repo.

- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)
- Email: your.email@example.com

## Roadmap

```mermaid
gantt
    title 30-day DevOps roadmap
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Week 1
    Linux, Shell, Git, Networking   :w1, 2026-12-18, 7d
    section Week 2
    AWS and Docker                  :w2, 2026-12-25, 7d
    section Week 3
    Jenkins CI/CD and Kubernetes    :w3, 2027-01-01, 7d
    section Week 4
    Terraform, Monitoring, DevSecOps :w4, 2027-01-08, 7d
    section Finish
    Resume, interview prep, apply   :w5, 2027-01-15, 2d
```

## Projects

| # | Project | What it shows | Stack | Status |
| --- | --- | --- | --- | --- |
| 1 | [Linux server health monitor](https://github.com/YOUR-USERNAME/linux-server-health-monitor) | Bash automation, cron, alerting | Bash, Nginx, cron | 🟡 In progress |
| 2 | [Dockerized 2-tier app on AWS](https://github.com/YOUR-USERNAME/dockerized-2tier-app-aws) | Containers, VPC, EC2 deployment | Docker, Compose, AWS | ⚪ Planned |
| 3 | [Jenkins CI/CD to Kubernetes](https://github.com/YOUR-USERNAME/jenkins-cicd-kubernetes) | Automated build, test, deploy | Jenkins, Docker, K8s | ⚪ Planned |
| 4 | [DevSecOps pipeline on AWS](https://github.com/YOUR-USERNAME/devsecops-pipeline-aws) | IaC, security scans, monitoring | Terraform, EKS, Trivy, Grafana | ⚪ Planned |

## How a project flows (capstone)

```mermaid
flowchart LR
    A[git push] --> B[CI pipeline]
    B --> C[Unit tests]
    C --> D[SonarQube scan]
    D --> E[Docker build]
    E --> F[Trivy image scan]
    F --> G[Push to registry]
    G --> H[Helm deploy to Kubernetes]
    H --> I[Prometheus + Grafana]
```

## Daily log

<!-- LOG-START -->
| Day | Topic | Notes |
| --- | --- | --- |
| 01 | Linux basics | [read](notes/day01-linux-basics.md) |
<!-- LOG-END -->

<details>
<summary><b>How this README updates itself</b></summary>

A GitHub Action (`.github/workflows/update-progress.yml`) runs on every push to `main`.
It counts the `notes/dayNN-*.md` files, then rewrites the progress bar and the daily log above.

</details>

## Key learnings

<details>
<summary>Week 1: Linux, Shell, Git, Networking</summary>

- Add your top 3 learnings here at the end of the week.

</details>

<details>
<summary>Week 2: AWS and Docker</summary>

- Add your top 3 learnings here at the end of the week.

</details>

<details>
<summary>Week 3: Jenkins CI/CD and Kubernetes</summary>

- Add your top 3 learnings here at the end of the week.

</details>

<details>
<summary>Week 4: Terraform, Monitoring, DevSecOps</summary>

- Add your top 3 learnings here at the end of the week.

</details>

---

<p align="center">⭐ If this helps you start your own DevOps journey, star the repo and follow along.</p>
