<div align="center">

<img src="assets/banner.svg" alt="Pon Prapanjan Prabhu, DevOps and Cloud Engineer, Full-Stack Developer" width="100%" />

<img src="assets/typing.svg" alt="DevOps Engineer and Cloud Engineer. Terraform, Kubernetes, AWS, Docker, GitHub Actions, Jenkins, Prometheus, Grafana. Go, Python, TypeScript." width="100%" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-prapanjan--prabhu-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prapanjan-prabhu/)
[![Pon Prapanjan Prabhu](https://img.shields.io/badge/-Pon_Prapanjan_Prabhu-0f172a?style=flat-square&logo=vercel&logoColor=white)](https://prapanjanprabhu-portfolio.vercel.app/)
![Location](https://img.shields.io/badge/Tenkasi%2C_Tamil_Nadu-312e81?style=flat-square&logo=googlemaps&logoColor=white)
![Education](https://img.shields.io/badge/B.Tech_AI_%26_DS-Final_Year-0f172a?style=flat-square)
![Open to work](https://img.shields.io/badge/Open_to-DevOps_%26_Cloud_roles-16a34a?style=flat-square)

</div>

## Summary

Final-year B.Tech student in Artificial Intelligence and Data Science at Ramco Institute of Technology. I design and ship **cloud-native delivery pipelines, platform tooling and full-stack products**, and I treat security, testing and documentation as part of the build rather than a later step.

My work sits at the point where software meets infrastructure: Infrastructure as Code on AWS, Kubernetes delivery with zero-downtime rollouts, supply-chain-aware CI, and services written in Go, Python and TypeScript. My final-year research project studies a real operational problem, **infrastructure drift in Terraform-managed Kubernetes clusters**.

**Open to opportunities** in DevOps and cloud engineering roles, including graduate and internship positions. My portfolio: [Pon Prapanjan Prabhu](https://prapanjanprabhu-portfolio.vercel.app/). You can also reach me on [LinkedIn](https://www.linkedin.com/in/prapanjan-prabhu/).

## Core competencies

| Domain | Tools and practices |
| :--- | :--- |
| **Cloud and infrastructure** | AWS (EKS, ECR, EC2, IAM with GitHub OIDC, Amplify, S3, Location Service), Terraform, Kubernetes, Kustomize, Docker, Nginx, Cloudflare |
| **CI/CD and supply chain** | GitHub Actions, Jenkins, SonarQube quality gates, Trivy, Semgrep, Gitleaks, gosec, govulncheck, OSV-Scanner, cosign, Syft SBOMs, pinned actions and image digests |
| **Observability** | Prometheus, Grafana, liveness, readiness and startup probes, synthetic checks |
| **Backend** | Go, Python (FastAPI, Django, DRF, Flask), Node.js, PostgreSQL, MySQL, Redis, REST and WebSocket APIs |
| **Frontend** | TypeScript, React, Next.js, Vite, Tailwind CSS, Three.js, Playwright and Vitest |
| **Applied AI** | MCP servers, Whisper, Hugging Face models, local fine-tuning, FFmpeg pipelines, geospatial data analysis |

<div align="center">
<img src="assets/tech-marquee.svg" alt="Technology stack: Go, Python, TypeScript, React, Next.js, Node.js, Django, FastAPI, PostgreSQL, Docker, Kubernetes, Terraform, AWS, GitHub Actions, Jenkins, Prometheus, Grafana, Nginx, Linux, Git" width="100%" />
</div>

## Featured projects

### [DriftOwn](https://github.com/prapanjanprabhu/Driftown): telling real drift from expected drift
`Python` `Terraform` `Kubernetes` `Audit logs` &nbsp;|&nbsp; Final-year project

Terraform reports every difference between code and the live cluster, so an autoscaler changing `replicas` looks the same as an engineer running `kubectl scale`. DriftOwn adds the missing question: **who changed this field, and were they allowed to?**

<img src="assets/drift-flow.svg" alt="DriftOwn pipeline: terraform plan, drift reader, owner finder, identity check, classifier, with verdicts EXPECTED, REAL and NEEDS_REVIEW" width="100%" />

- The manager name in `managedFields` is chosen by the client and can be faked. The audit log records the identity the API server authenticated, which a client cannot set, so DriftOwn treats it as the source of truth.
- Strictly read-only, evaluated on ten drift scenarios, and grounded in an IEEE/ACM UCC 2024 base paper.

### [Devagent](https://github.com/prapanjanprabhu/Devagent): from `git push` to a running cluster
`Next.js 15` `TypeScript` `Postgres` `Terraform` `AWS EKS` `GitHub Actions` `Trivy`

An AI front desk for appointment businesses such as salons and clinics. Customers book and pay deposits through the assistant; the engineering focus is a delivery path with no manual steps.

<img src="assets/devagent-flow.svg" alt="Devagent delivery: developer pushes to GitHub Actions, the image goes to Amazon ECR and is deployed to a Terraform-built AWS EKS cluster with a load balancer, two web pods and Postgres, monitored by Prometheus and Grafana" width="100%" />

- Terraform provisions the VPC, the EKS cluster, the registry and the deploy role. The web pods are stateless, so any pod can serve any request.
- GitHub Actions authenticates to AWS through OIDC, so **no long-lived cloud credentials live in the repository**. Images are scanned with Trivy and run as non-root.

### More projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**Healthcare Deserts of Tamil Nadu**](https://github.com/prapanjanprabhu/healthcare-map) | Measures the distance from **16,113 towns and villages** to the nearest hospital; **1,359 (8.4%) are more than 10 km away**. The interactive map gives real road routes and drive times. | Python, MapLibre, Amazon Location Service |
| [**Clipwright**](https://github.com/prapanjanprabhu/clipwright) | Turns a video into a YouTube title, description, tags and chapters, using a self-fine-tuned model, fully local on one 8 GB GPU. | Python, FastAPI, FFmpeg, Whisper, Qwen2.5 |
| [**django-k8s-terraform-cicd**](https://github.com/prapanjanprabhu/django-k8s-terraform-cicd) | Django and MySQL on Kubernetes with Terraform; Actions tests every push, publishes a SHA-tagged image and rolls back a failed rollout. | Django, Docker, Kubernetes, Terraform |
| [**devops-node-capstone**](https://github.com/prapanjanprabhu/devops-node-capstone) | Jenkins builds a Node.js image, pushes it to Docker Hub and deploys to EC2 over SSH, with Prometheus and Grafana monitoring. | Jenkins, Docker, AWS EC2, Prometheus, Grafana |
| [**CI-CD-SonarQube-Docker**](https://github.com/prapanjanprabhu/CI-CD-SonarQube-Docker) | Jenkins pipeline with a SonarQube quality gate that blocks the build, then Docker packaging. | Jenkins, SonarQube, Maven, Docker |

## Engineering practices

- **Security in the pipeline.** Pinned GitHub Actions and base-image digests, secret scanning, static analysis, dependency and image vulnerability scans, signed releases with an SBOM.
- **Tested behaviour.** Unit, integration and browser end-to-end tests, including database-backed tests for tenant isolation and migrations.
- **Honest documentation.** Architecture decision records, threat models and runbooks; status tables that separate what is verified from what is still pending.
- **Reproducibility.** Everything runs from documented commands, with Docker Compose for local environments and Terraform for cloud ones.

## Additional work (private repositories)

- **Reliability platform in Go**: external uptime monitoring, status pages, incident management and on-call, synthetic browser checks and domain security watch.
- **Self-hosted deployment platform**: a Go agent on each server, a FastAPI control plane and a Next.js dashboard for deploying, scaling, routing and rolling back applications on Windows and Linux.
- **3D building design studio**: a browser tool built with React and Three.js, with map-driven site planning and IFC and OBJ export.
- **MCP server for NBA and NAAC accreditation**: computes outcome attainment and maps evidence to criteria, running entirely on the institution's own machine.
- **English to Tamil translation extension**: a Chrome extension backed by FastAPI and IndicTrans2.

## Education

**Ramco Institute of Technology**, Rajapalayam: B.Tech, Artificial Intelligence and Data Science (Anna University), 2023 to May 2027.

## GitHub activity

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=prapanjanprabhu&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=818cf8&icon_color=818cf8">
  <img src="https://github-readme-stats.vercel.app/api?username=prapanjanprabhu&show_icons=true&theme=default&hide_border=true&title_color=312e81&icon_color=4f46e5" alt="GitHub stats" height="165" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=prapanjanprabhu&theme=dark&hide_border=true&background=0d1117&ring=818cf8&fire=818cf8&currStreakLabel=818cf8">
  <img src="https://streak-stats.demolab.com/?user=prapanjanprabhu&theme=default&hide_border=true&ring=4f46e5&fire=4f46e5&currStreakLabel=312e81" alt="GitHub streak" height="165" />
</picture>
</div>

<img src="assets/footer.svg" alt="" width="100%" />
