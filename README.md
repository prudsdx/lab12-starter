# LAB12 – Azure Kubernetes Service (AKS), ACR ir Helm

```mermaid
---
config:
  layout: dagre
  flowchart:
    nodeSpacing: 18
    rankSpacing: 24
---
flowchart LR
    subgraph Build["1. GitHub ir Docker"]
        direction TB
        Git["VS Code<br/>Git / GitHub"]
        Actions["GitHub Actions<br/>Docker Build<br/>v1 → v2"]
        GHCR[("GHCR<br/>Public images")]
        Git --> Actions --> GHCR
    end

    subgraph Azure["2. Azure infrastruktūra"]
        direction TB
        Bicep["Bicep + Azure CLI"]
        ACR[("Azure Container<br/>Registry (ACR)<br/>v1 · v2")]
        AKS["Azure Kubernetes<br/>Service (AKS)<br/>Control Plane · Node Pool"]
        Bicep --> ACR
        Bicep --> AKS
        ACR -->|Image pull| AKS
    end

    subgraph Apps["3. Aplikacijos valdymas"]
        direction TB
        Kubectl["kubectl · lab12<br/>Deployment · Service<br/>HPA"]
        Helm["Helm<br/>Install · Upgrade<br/>Rollback"]
        DEV["DEV<br/>ClusterIP"]
        PROD["PROD<br/>LoadBalancer"]
        Kubectl --> Helm
        Helm --> DEV & PROD
    end

    Build -->|GHCR → ACR| Azure
    Azure --> Apps

    style Git fill:#e1bee7,stroke:#6a1b9a,color:#222
    style Actions fill:#ffe082,stroke:#ef6c00,color:#222
    style GHCR fill:#ffe082,stroke:#ef6c00,color:#222
    style Bicep fill:#b3e5fc,stroke:#0277bd,color:#222
    style ACR fill:#b3e5fc,stroke:#0277bd,color:#222
    style AKS fill:#b3e5fc,stroke:#0277bd,color:#222
    style Kubectl fill:#c8e6c9,stroke:#2e7d32,color:#222
    style Helm fill:#c8e6c9,stroke:#2e7d32,color:#222
    style DEV fill:#dbeafe,stroke:#2563eb,color:#222
    style PROD fill:#ccfbf1,stroke:#0f766e,color:#222
```

## Ką ir kada keisti?

| Etapas | Failas | Pakeitimas | Docker Image |
|---|---|---|---|
| 1. Pasiruošimas | `app.js` | Tik `IMAGE_MESSAGE` tekstas | Sukurti v1 |
| 5. Diegimas | `app.yaml` | `PAKEISKITE_ACR`, `APP_OWNER` | v1 |
| 6. Rolling Update | `app.yaml` | `APP_TITLE`, `APP_COLOR` | v1 |
| 7–8. Pod atkūrimas, HPA | — | Pod trynimas ir apkrova | v1 |
| 9. Naujas atvaizdas | `app.js` | Tik `IMAGE_MESSAGE` tekstas | Sukurti v2 |
| 9. V2 diegimas | `app.yaml` | Tik `image:` žyma `v1` → `v2`, po build/import | v2 |
| 10. AKS Upgrade | — | Control Plane ir Node Pool versijos | v2 |
| 11.1. Helm Install | `helm/lab12-web/values.yaml` | `image.repository`, `app.owner` | v2 |
| 11.2. Helm Upgrade | `helm/lab12-web/values-dev.yaml` | `app.color: "#dc2626"`, `hpa.minReplicas: 2`, `hpa.maxReplicas: 3` | v2 |
| 11.3. Helm Rollback | — | `helm rollback lab12-dev 1 -n lab12-dev --wait --timeout 10m` | v2 |

Po kiekvieno failų redagavimo išsaugokite pakeitimus, atlikite Git Commit ir Push (arba Sync Changes). Prieš diegimą Cloud Shell vykdykite `git pull`. GitHub Actions paleiskite tik kuriant v1 arba v2. Prieš pirmąjį importą Bash aplinkoje naudokite mažąsias raides: `GH_OWNER="${GH_OWNER,,}"`.

## Aplikacijos kodas ir konfigūracija

- `IMAGE_MESSAGE` yra programiniame kode (`app.js`). Norint pakeisti tekstą veikiančioje aplikacijoje, reikia naujo Docker atvaizdo, importo į ACR ir diegimo.
- `APP_TITLE`, `APP_COLOR`, `APP_OWNER` yra vykdymo konfigūracija. `app.yaml` skirta pradinei `lab12` aplinkai, o Helm diegimams naudojami `values.yaml` ir atskirų aplinkų values failai. Keičiant šiuos parametrus nereikia naujo atvaizdo.
- Docker Image žyma automatiškai įrašoma per GitHub Actions ir Dockerfile. Tai build metu įrašyta žyma, o ne image digest. Nėra atskiro `APP_VERSION` parametro.
- DEV ir PROD naudoja tą patį v2 atvaizdą. DEV pakeitimai neturi paveikti PROD. Po rollback grįžta pradinė DEV spalva ir HPA 1–2. Git failai rollback metu nekeičiami.
- `values-prod.yaml` redaguoti nereikia: PROD paveldi bendrus HPA 2–5, LoadBalancer, autorių ir atvaizdą.

## Kubernetes versijos ir teisės

Svetainėje rodomos API Server (`/version`) ir Node (`status.nodeInfo.kubeletVersion`) versijos. Pod neturi atskiros Kubernetes versijos. Informacija atnaujinama serverio pusėje kas 15 s.; paspaudus naujos užklausos mygtuką atnaujinamas matomas rezultatas. Pod vardas, IP, Node vardas ir namespace gaunami per Downward API.

`app.yaml` aprašo šešis objektus: ServiceAccount, ClusterRole, ClusterRoleBinding, Deployment, Service, HPA. Helm sukuria analogiškus objektus. RBAC suteikia `get` teisę `/version` ir Node objektams visame klasteryje, ne Secret ar resursų keitimui. Jei teisės ribojamos, kreipkitės į dėstytoją.

`/healthz`, `/api/info` ir `/api/load` naudojami tikrinimui ir apkrovos bandymui. Šis starter paketas skirtas naudoti su **Check-Lab12 v1.2**. Tai laikina mokomoji aplikacija, ne produkcijai. Atlikę patikrą ir išsaugoję ataskaitą pašalinkite tik savo LAB12 Resource Group.
