<h1 align="center">Hi, I'm Vishnu Kiran Kothakapu</h1>
<!-- <img width="2000" height="400" alt="image" src="https://github.com/user-attachments/assets/3dc69bdd-a027-41e9-8b4e-23972897aeaf" />

<p align="center">
  <b>Full Stack Engineer • Cloud/DevOps • Open Source Contributor </b>
</p> -->


<p align="center">
  <a href="https://github.com/vishnukothakapu/merge-cafe">
    <img src="./merge-cafe.svg" alt="Vishnu's Merge Café - animated pixel-art café powered by GitHub activity" width="880" />
  </a>
  <br />
  <sub>☕ Powered by <a href="https://github.com/marketplace/actions/merge-cafe">Merge Café</a> - a living pixel-art café for GitHub profiles</sub>
</p>
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=vishnukothakapu&label=Profile%20Views&color=0e75b6&style=flat" alt="vishnukothakapu" />
</p>

---
I build distributed systems, cloud-native infrastructure, and developer tooling, with a strong focus on open-source engineering.

▸ **Maintainer & Code Owner** · [Node Readiness Controller Plugin for Headlamp](https://github.com/headlamp-k8s/plugins/tree/main/node-readiness-controller)<br>
▸ **Member** · [Kubernetes](https://github.com/kubernetes/kubernetes) & [Kubernetes SIGs](https://github.com/kubernetes-sigs)<br>
▸ **LFX '26 Mentee** · [CNCF / Kubernetes](https://mentorship.linuxfoundation.org/programs/00419a67-c8d8-4c02-af7c-b3e72b3596bd) · Building the Headlamp plugin for Node Readiness Controller.<br>
▸ **Maintainer** · [LinkID](https://github.com/vishnukothakapu/linkid) · Building an open-source persistent identity platform with 100+ contributors.<br>
▸ **Ex-SDE Intern** · Neural Network Labs · Built AI content-generation workflows using React and Konva.js, integrating Node.js gateways with FastAPI inference services.

---

### About Me

I'm a **B.Tech + MBA (Dual Degree)** student at **IIITM Gwalior**, passionate about building **scalable, distributed systems** across web, cloud, and Web3.
I enjoy working across the stack: crafting intuitive UIs, designing secure **microservices**, and deploying **production-ready distributed systems** on cloud infrastructure.
I actively contribute to **open source**, particularly within the **CNCF/Kubernetes ecosystem**, and love turning ideas into real-world, reliable software.

---

### Tech Stack

<h4>Languages & Frameworks</h4>
<p>
  <img src="https://skillicons.dev/icons?i=go,ts,js,cpp,react,nextjs,nodejs,express" />
</p>

<h4>Databases & Storage</h4>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,prisma,firebase,supabase" />
</p>

<h4>Cloud & DevOps</h4>
<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,vercel,prometheus" />
</p>

<h4>Tools</h4>
<p>
  <img src="https://skillicons.dev/icons?i=postman,git,bash,linux" />
</p>

---

### Experience

**LFX Mentee · CNCF / Kubernetes**  
*September 15 – November 15, 2026 · Remote*

- Built the [Node Readiness Controller plugin for Headlamp](https://github.com/headlamp-k8s/plugins/tree/main/node-readiness-controller) so cluster operators can trace a node’s `NoSchedule` taint to the readiness rule and condition behind it.
- Added a dry-run view that shows which nodes a rule would affect and which taints it would apply.
- Used Kubernetes Lease renewals to show controller health alongside rule evaluation results, helping operators see when the controller last reported in.

**Full Stack Developer Intern - Neural Network Labs**  
*May 2025 – Aug 2025 (Remote)*

- Built production-grade frontend and backend features for **AI-powered meme, infographic, and ad generation platforms**.
- Integrated ML inference APIs using **FastAPI** with a structured **Node.js backend**.
- Developed interactive visual editors using **Konva.js** and deployed services on **AWS and Linode/DigitalOcean**.
- Collaborated with ML engineers to optimize workflows, reducing API response times by **25%**.

---
### OSS Contributions

| Organization | Pull Requests |
|---|---|
| Headlamp | [Pull Requests](https://github.com/kubernetes-sigs/headlamp/pulls/vishnukothakapu) |
| Headlamp Plugins | [Pull Requests](https://github.com/headlamp-k8s/plugins/pulls/vishnukothakapu) |
| Node Readiness Controller | [Pull Requests](https://github.com/kubernetes-sigs/node-readiness-controller/pulls/vishnukothakapu) |
| Podman | [Pull Requests](https://github.com/podman-container-tools/podman/pulls/vishnukothakapu) |
| Prometheus | [Pull Requests](https://github.com/prometheus/prometheus/pulls?q=is%3Apr+author%3Avishnukothakapu+is%3Aclosed) |

---
### Featured Projects

**Atlas - Self-Healing Distributed Cache**  
`Golang` `Distributed Systems` `Consistent Hashing` `Concurrency`  
- Architected a distributed in-memory key-value cache in Go implementing consistent hashing, request routing, partition
replication, and concurrent node communication for horizontally scalable data distribution across multiple nodes.  
- Built self-healing cluster capabilities including heartbeat-based failure detection, automatic failover, replica routing,
and incremental operation-log recovery to maintain high availability and consistency during node failures.
- Engineered durable storage using Write-Ahead Logging (WAL), periodic snapshots, and crash recovery mechanisms
ensuring data persistence, fast startup reconstruction, and fault-tolerant operation across distributed nodes.

**LinkID - Professional Identity Platform (Maintainer)**  
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Open Source` `100+ Contributors` `GSSoC/NSoC`  
- Architected and built a persistent identity redirect platform from scratch using Next.js, TypeScript, and PostgreSQL (via Prisma ORM), where a single stable URL (e.g., `linkid.qzz.io/username/linkedin`) resolves to a user's current profile link, decoupling the public-facing URL from the underlying destination, so users can update any linked profile without breaking shared links.
- Grew and maintain the project as founder, scaling it to **100+ contributors** through GSSoC (GirlScript Summer of Code) and NSoC, establishing contributor workflows, PR review processes, and project governance for a fully open-source codebase.
- Own end-to-end technical direction,schema design and redirect logic in Next.js/Prisma/PostgreSQL, while mentoring contributors and reviewing community pull requests.

**ChitSetu - Decentralized Chit Fund Platform (Web3 Developer)**  
`Solidity` `Ethers.js` `Hardhat` `go-ethereum` `OpenZeppelin` `Polygon Amoy` 
- Designed and deployed smart contracts on Polygon Amoy using Hardhat + OpenZeppelin, covering member onboarding, contribution cycles, auction bidding, and payout distribution..  
- Built a Go-based Web3 integration service (go-ethereum) that automates a mint → confirm → deposit pipeline, bridging Razorpay fiat payments with on-chain ERC-20 token provisioning asynchronously post-payment.
- Implemented a cron-driven blockchain retry system with multi-state tracking (minting → pending → confirmed/failed) in MongoDB, ensuring eventual consistency between off-chain payments and on-chain records with zero silent failures

**QueueForge - Distributed Job Queue System**  
`Golang` `PostgreSQL` `Redis` `Prometheus` `Docker`  
- Built a distributed task processing system using Redis-backed worker pools supporting high-throughput asynchronous
job execution with horizontal scalability, configurable concurrency, and priority-based task scheduling.
- Engineered fault-tolerant retry mechanisms and worker-pool concurrency management ensuring reliable job execution,
graceful recovery under partial system failures, and zero message loss guarantees.
- Integrated Prometheus observability layer exposing 10+ real-time metrics including queue depth, job throughput,
worker utilization, and failure rates enabling proactive production monitoring and alerting.
---



### Holopin Badges

<p align="center">
  <a href="https://holopin.io/@vishnukothakapu">
    <img src="https://holopin.me/vishnukothakapu" alt="Holopin Badges" />
  </a>
</p>

---


### 📊 GitHub Stats
<p align="center">&nbsp;<img src="https://github-readme-stats-test-mu.vercel.app/api?username=vishnukothakapu&theme=tokyonight&count_private=true&border_radius=6&show_icons=true&locale=en&cache_seconds=7200&hide_border=true" alt="vishnukothakapu" /></p>

<p align="center">
  <a href="https://github.com/tico88612/devstats-card">
    <img src="https://devstats.me/?username=vishnukothakapu&theme=tokyonight" alt="DevStats Card" />
  </a>
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=vishnukothakapu&show_icons=true&theme=radical" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=vishnukothakapu&layout=compact&theme=radical" height="160"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=vishnukothakapu&theme=radical" />
</p>

<p align="center">
  <img src="https://readme-summary-cards.vercel.app/api/cards/profile-details?username=vishnukothakapu&theme=radical" />
</p>



---

### 📫 Connect With Me

- 💼 LinkedIn: <a href="https://linkedin.com/in/kothakapuvishnukiran">kothakapuvishnukiran</a>  
- 📧 Email: <a href="mailto:kothakapuvishnukiran@gmail.com">kothakapuvishnukiran@gmail.com</a>  
- 💻 GitHub: <a href="https://github.com/vishnukothakapu">vishnukothakapu</a>
