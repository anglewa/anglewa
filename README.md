  ## Hi there 👋

  I build and run small, self-hosted automation for web3 testnets: containerized agents, wallet-safe tooling, and on-chain
  experiments.

  **What I'm working on**
  - 🧠 **GenLayer:** experimenting with Intelligent Contracts (Python) on the Bradbury testnet
  - 🤖 **Testnet agents:** sandboxed bots that run in rootless Podman containers, keep keys in encrypted keystores, and need
  human approval for anything that signs
  - 📡 **Signal tooling:** a lightweight Telegram radar that filters public channels for new testnets and campaigns

  **Stack**

  ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
  ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
  ![Podman](https://img.shields.io/badge/Podman-892CA0?logo=podman&logoColor=white)
  ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
  ![EVM](https://img.shields.io/badge/EVM-3C3C3D?logo=ethereum&logoColor=white)
  ![GenLayer](https://img.shields.io/badge/GenLayer-Intelligent%20Contracts-111111)

  **How I build**
  - Least privilege by default: no root, no shared sockets, one container per bot
  - Pinned dependencies and lockfiles, reviewed before they run
  - Secrets stay in encrypted files, never on the command line or in logs
