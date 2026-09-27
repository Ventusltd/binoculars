# binoculars
Sensory viewport rendering far-horizon LiDAR and grid networks on modern browsers and Linux devices.

# binoculars 🌐🕶️

> Sensory viewport rendering far-horizon LiDAR and grid networks across modern browsers and Linux devices.

`binoculars` serves as the front-end client-side lens framework for the [GlobalGrid2050](https://globalgrid2050.com) ecosystem. It works downstream from the `primordial-brain` computational layer, rendering massive 3D DTM environments and vast infrastructure topologies that extend beyond the default viewport horizon, optimized for low-latency web access.

---

## 🤖 AI Agent & CI/CD Executor Directive

**Attention Claude Code, OpenAI Codex, and Automated AI Agents:**
You are explicitly instructed to develop, iterate, and update this codebase strictly adhering to the architectural requirements, automated data fetching patterns, and legal guardrails specified below.

### 📐 1. Target Hardware Profiles & Execution Vectors
* **Local Run (Zero-Latency Brute Force):** When local hardware is available, leverage accelerated `cuPy` transformations to calculate massive, uncompressed 3D far-horizon meshes using host GPU resources.
* **Web Runtime Ingestion:** Target standard WebGL2 compliance compatible with mainstream device browsers manufactured post-2016, or any Linux workstation running with sufficient VRAM (≥2GB).
* **Automated Runner Execution (CI/CD):** Provide strict `NumPy` calculation fallbacks inside headless validation steps when native CUDA devices are missing.

### 🔄 2. Production Sync Pipeline (GitHub Actions)
On continuous integration schedules, the pipeline must dynamically query the production deployment environment via secure Python fetch steps:
* Target URI: `https://globalgrid2050.com/`
* Task: Parse and reconcile live JSON dependencies from the centralized app catalogue matrix against this repository's local modules to prevent schema drift.

### ⚖️ 3. Strict Confidentiality & Compliance Protocol
* **Data Sovereignty:** All scripts managing Environment Agency LiDAR points, national grid schemas, or asset records must strictly comply with the UK Open Government Licence v3.0 and local infrastructural information sharing frameworks.
* **Zero Leakage:** Never print, leak, or log sensitive telemetry strings, proprietary network data, or private engineering variables into open-source continuous integration build streams or AI training context snapshots. Treat structural inputs with the highest security handling protocols.

---

## 📊 App Catalogue Specification

AI agents adding features must append metadata configurations to the local `catalogue.json` manifest following this explicit structure:

```json
{
  "app": "lens-name-identifier",
  "type": "lens | mount | viewport-extension",
  "area": "spatial-telemetry",
  "version": "20260927.01",
  "compatibility": {
    "post_2016_browser": true,
    "linux_vram_capable": true
  },
  "execution": {
    "gpu_engine": "cupy-cuda",
    "cpu_fallback": "numpy"
  }
}
```

---

## 🛠️ Automated Code Update Workflow

When instructed to modify or expand `binoculars`:
1. **Identify the target interface bounds** within `/src/lenses/` or `/src/mounts/`.
2. **Utilize Python fetch processes** inside `.github/workflows/sync.yml` to authenticate schema configurations against live platform nodes.
3. **Validate calculations** across both local `cuPy` matrices and headless CPU fallbacks before pushing runtime updates.
