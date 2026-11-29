# Hi, I'm Eugene Vincent 👋

**CS @ UIC '28 · DevOps & AI infrastructure · I run a Kubernetes homelab like production and build cost-aware LLM routing**

[🌐 chai-homelab.com](https://chai-homelab.com) · [💼 LinkedIn](https://linkedin.com/in/eugenevincent) · [📄 Resume](https://chai-homelab.com/resume) · [✉️ Contact](https://chai-homelab.com/contact)

---

## About me

I'm a junior studying Computer Science at the University of Illinois Chicago, where I'm a Chancellor's Fellows Scholar. I live in Aurora, IL, and most of what I know about infrastructure I learned the hard way: by running a server under my desk that my friends actually use, and fixing it every time it broke. Building projects that real users rely on has become a favorite pastime of mine.

Before I had any tech experience, I worked at a local Indian restaurant, and in 2023 I co-ran a small startup with friends, Shift Productivity Tools, building web dashboards for small businesses. That's where I learned to care about the people using the thing, not just the code. I still build websites for local businesses on the side.

Most of my time goes into a few things:

- **A single-node k3s cluster** that I treat like a production service: everything is deployed by GitOps (Argo CD), monitored with Prometheus, Grafana and Loki, and alerts go to Discord with a local-LLM root-cause summary attached. It hosts a Minecraft server for my friends, and the live stats on my website come straight from it.
- **Aria**, an iPhone music player I built from scratch in SwiftUI because I wanted one that plays my own files well, with a real equalizer and no subscription.
- **Local AI that's honest about cost.** I run models on a 16 GB AMD GPU and built a router that sends each task to the cheapest model that can actually handle it. I also reproduced an NVIDIA paper on converting LLM agents to small models, where a 3.2 GB fine-tuned model beat a 9.5 GB purpose-built one (0.82 vs 0.62) on a held-out set.

I'm looking for **Summer 2027 internships in DevOps, SRE, platform, or AI infrastructure**, ideally in Chicago. Outside of code, I bowl, play rocket league, and tinker with audio gear.


## Technical skills

| Area | Tools |
|---|---|
| **DevOps / SRE** | Kubernetes (k3s), Argo CD (GitOps), Helm, Prometheus, Grafana, Loki, AlertManager, Traefik, GitHub Actions CI/CD |
| **Cloud** | Azure (AKS, Functions, Key Vault · AZ-900 certified), Cloudflare (Pages, DNS, Workers), Docker, Tailscale |
| **AI / LLMOps** | llama.cpp, Ollama, Qwen, Claude API, model routing, evals, telemetry, QLoRA fine-tuning (MLX) |
| **iOS** | Swift, SwiftUI, AVFoundation, XCTest |
| **Languages** | Python, Swift, JavaScript / TypeScript, C++, Java, Bash |

## Featured projects

### 📱 iOS

| Project | What it is |
|---|---|
| **[Aria](https://github.com/evince55/Aria)** | A free, open-source iPhone music player for music you already own: a 10-band EQ with AutoEQ headphone profiles, smart playlists, and streaming from your own server. SwiftUI, zero third-party dependencies, 475 tests. *Includes a [video demo](https://youtu.be/6-EzJsHOPM0).* |

### 🛠️ DevOps & infrastructure

| Project | What it is |
|---|---|
| **[Minecraft Monitoring](https://github.com/evince55/minecraft-monitoring)** | Production-style observability for a game server on my home k3s cluster. Grafana dashboards, Discord alerts with AI root-cause analysis, and a 12-command Discord bot, all deployed by Argo CD. |
| **[chai-homelab.com](https://github.com/evince55/career-portal)** | My portfolio site, built with zero dependencies and deployed to Cloudflare Pages by GitHub Actions. Its [live dashboard](https://chai-homelab.com/dashboard) shows real metrics from the cluster. |

### 🤖 AI & LLMOps

| Project | What it is |
|---|---|
| **[aria-llmops](https://github.com/evince55/aria-llmops)** | A tool that routes every AI request to the cheapest model that can handle it, then measures whether that actually saved money. Standard library only, 700+ tests, plus a [write-up](https://github.com/evince55/aria-llmops/blob/main/docs/REPRODUCTION.md) reproducing NVIDIA's small-model agent paper. |

## Let's connect

If you're hiring for an internship, want a website for your business, or just want to talk homelabs, I'd love to hear from you. The fastest way to reach me is [LinkedIn](https://linkedin.com/in/eugenevincent) or the [contact page](https://chai-homelab.com/contact) on my site.
