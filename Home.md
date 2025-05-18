# toc-lp-kit Wiki

Welcome to the **toc-lp-kit** Wiki! This project provides a fully containerized HF digital receive node stack—ideal for rapid Listening Post deployments on a single Ubuntu host (e.g., Raspberry Pi Node + RTL-SDR v4).

---

## 📖 Overview

**toc-lp-kit** enables you to:

- Decode JS8Call traffic on 7.078 MHz USB  
- Maintain accurate time sync via Chrony  
- Pipe RTL-SDR → sox → PulseAudio → JS8Call all in Docker  
- Spin up your Listening Post with one command

---

## 🚀 Quick Start

For high-level setup instructions, see the [README](https://github.com/cywf/toc-lp-kit/blob/main/README.md).

---

## 📚 Navigation

- [Architecture](Architecture) – how the containers & data flow fit together  
- [Deployment](Deployment) – prerequisites and bring-up steps  
- [Usage](Usage) – running JS8Call and accessing logs  
- [Configuration](Configuration) – tuning parameters and time sync tweaks  
- [Troubleshooting](Troubleshooting) – common errors and fixes  
- [Roadmap](Roadmap) – planned features & versioning schedule