# 🚀 Déploiement d'un Modèle CV YOLO avec TorchServe

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-brightgreen.svg)](https://www.docker.com/)
[![TorchServe](https://img.shields.io/badge/TorchServe-Powered-orange.svg)](https://pytorch.org/serve/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Gateway-teal.svg)](https://fastapi.tiangolo.com/)

## 📋 Vue d'Ensemble

Ce projet démontre le déploiement complet et production-ready d'un modèle de détection d'objets **YOLOv8** en utilisant **TorchServe** comme serveur d'inférence haute performance et **FastAPI** comme API Gateway. L'architecture conteneurisée permet un déploiement scalable, isolé et facilement maintenable.

### 🎯 Objectifs du Projet

- Déployer un modèle YOLO en production avec TorchServe
- Créer une API Gateway pour simplifier les interactions
- Implémenter un pipeline de versionnage de modèles
- Supporter le rollback et le redéploiement automatisés
- Conteneuriser l'ensemble de l'architecture avec Docker Compose

### ✨ Fonctionnalités Clés

- **🔥 TorchServe Backend** : Service d'inférence haute performance avec gestion native des modèles PyTorch
- **⚡ API Gateway FastAPI** : Interface REST conviviale avec documentation Swagger automatique
- **🐳 Architecture Conteneurisée** : Déploiement isolé et scalable via Docker Compose
- **🔄 Gestion du Cycle de Vie** : Support complet pour le redéploiement (v2) et le rollback
- **📦 Multi-Format** : Modèle disponible en PyTorch (`.pt`) et ONNX (`.onnx`) pour compatibilité accrue
- **📊 Model Archive** : Packaging standardisé avec `.mar` files


---

## 🏗️ Architecture du Système

L'architecture suit un pattern de microservices avec séparation des responsabilités :

```mermaid
graph LR
    User([👤 Utilisateur]) --> Gateway[🌐 API Gateway<br/>FastAPI :8000]
    Gateway --> TS[🔥 TorchServe<br/>:8085]
    TS --> Model[(📦 Modèle YOLO<br/>v1/v2)]
    Model --> Storage[💾 Model Store]
```

### Composants

| Composant | Port | Description | Technologie |
|-----------|------|-------------|-------------|
| **API Gateway** | 8000 | Interface REST simplifiée pour les utilisateurs | FastAPI + Uvicorn |
| **TorchServe** | 8085 (Inference)<br/>8081 (Management) | Serveur d'inférence ML haute performance | PyTorch Serve |
| **Model Store** | Volume | Stockage persistant des archives `.mar` | Docker Volume |

### Flux de Requête

1. **Client** → Envoie une image via HTTP POST à l'API Gateway
2. **API Gateway** → Valide la requête et la transmet à TorchServe
3. **TorchServe** → Charge le modèle (si nécessaire) et effectue l'inférence
4. **Modèle YOLO** → Détecte les objets dans l'image
5. **Réponse** → Retourne les détections (bounding boxes, classes, scores)

---

## 📁 Structure du Projet

```
deploy-cv-yolo/
├── api-gateway/                  # Service API Gateway
│   ├── Dockerfile                # Image Docker FastAPI
│   ├── requirements.txt          # Dépendances Python
│   └── app/
│       ├── main.py              # Point d'entrée FastAPI
│       └── utils.py             # Fonctions utilitaires
├── serving/                      # Configuration TorchServe
│   └── torchserve/
│       ├── Dockerfile           # Image Docker TorchServe
│       └── config.properties    # Configuration TorchServe
├── models/                       # Modèles et poids
│   └── weights/
│       ├── best.pt              # Modèle PyTorch (actif)
│       └── best.onnx            # Export ONNX (bonus)
├── backup/                       # Versions précédentes
│   └── yolo_v1.mar              # Archive modèle v1
├── scripts/                      # Scripts d'automatisation
│   ├── package_mar_docker.sh    # Packaging MAR (Linux/Mac)
│   ├── package_mar.ps1          # Packaging MAR (Windows)
│   └── smoke_test.sh            # Tests de validation
├── samples/                      # Images de test
│   ├── street.jpg
│   └── person.jpg
├── reports/                      # Documentation technique
│   └── tp7_report.md
├── docker-compose.yml            # Orchestration des services
└── README.md                     # Ce fichier
```

---

## 🚀 Installation et Démarrage

### Prérequis

Assurez-vous d'avoir installé :

- **Docker** (version 20.10+) et **Docker Compose** (v2.0+)
- **Git** pour cloner le dépôt
- **PowerShell** (Windows) ou **Bash** (Linux/Mac)
- Au moins **4 GB de RAM** disponible
- Ports **8000** et **8085** disponibles

### Installation

#### 1. Cloner le Dépôt

```bash
git clone https://github.com/chaima-massaoudi/D-ploiement-d-un-mod-le-CV-YOLO-avec-TorchServe.git
cd deploy-cv-yolo
```

#### 2. Générer l'Archive du Modèle (.mar)

Le modèle doit être packagé au format `.mar` (Model Archive) pour TorchServe.

**Linux/Mac :**
```bash
chmod +x scripts/package_mar_docker.sh
bash scripts/package_mar_docker.sh
```

**Windows PowerShell :**
```powershell
powershell -ExecutionPolicy Bypass -File scripts\package_mar.ps1
```

**Résultat attendu :**
```
✅ Archive créée : models/yolo.mar
```

#### 3. Lancer les Services

```bash
# Construction et démarrage de tous les services
docker compose up -d --build

# Vérifier l'état des conteneurs
docker compose ps
```

**État attendu :**
```
NAME              STATE    PORTS
torchserve        Up       0.0.0.0:8085->8085/tcp
api-gateway       Up       0.0.0.0:8000->8000/tcp
```

#### 4. Vérifier le Déploiement

```bash
# Test de santé de l'API Gateway
curl http://localhost:8000/health

# Test de santé TorchServe
curl http://localhost:8085/ping
```

---

## 🧪 Utilisation et Tests

### Méthode 1 : Via l'API Gateway (Recommandé)

L'API Gateway fournit une interface simplifiée et documentée.

#### Documentation Interactive

Accédez à la documentation Swagger : **http://localhost:8000/docs**

#### Test avec PowerShell (Windows)

```powershell
# Prédiction sur une image
$response = Invoke-RestMethod -Uri "http://localhost:8000/predict" `
    -Method POST `
    -Form @{file = Get-Item -Path "samples/street.jpg"}

# Afficher les détections
$response | ConvertTo-Json -Depth 5
```

#### Test avec curl (Linux/Mac)

```bash
# Prédiction sur une image
curl -X POST "http://localhost:8000/predict" \
    -F "file=@samples/street.jpg"
```

#### Test avec Python

```python
import requests

# Envoyer une image pour détection
url = "http://localhost:8000/predict"
files = {"file": open("samples/street.jpg", "rb")}
response = requests.post(url, files=files)

# Afficher les résultats
print(response.json())
```

**Format de Réponse :**
```json
{
  "detections": [
    {
      "class": "person",
      "confidence": 0.92,
      "bbox": [120, 45, 250, 380]
    },
    {
      "class": "car",
      "confidence": 0.87,
      "bbox": [300, 150, 480, 320]
    }
  ],
  "count": 2,
  "inference_time_ms": 45
}
```

### Méthode 2 : Via TorchServe Direct

Pour un contrôle direct sur TorchServe.

**PowerShell :**
```powershell
Invoke-RestMethod -Uri "http://localhost:8085/predictions/yolo" `
    -Method POST `
    -InFile "samples/street.jpg" `
    -ContentType "application/octet-stream"
```

**curl :**
```bash
curl -X POST http://localhost:8085/predictions/yolo \
    -H "Content-Type: application/octet-stream" \
    --data-binary @samples/street.jpg
```

---

## 🔄 Gestion du Cycle de Vie du Modèle

### Scénario 1 : Redéploiement d'une Nouvelle Version (v2)

Lorsque vous avez entraîné un nouveau modèle avec de meilleures performances :

#### Étape 1 : Sauvegarder la Version Actuelle

```bash
# Copier l'archive actuelle dans backup/
cp models/yolo.mar backup/yolo_v1.mar
```

#### Étape 2 : Remplacer les Poids du Modèle

```bash
# Remplacer par les nouveaux poids entraînés
cp /chemin/vers/nouveau_best.pt models/weights/best.pt
```

#### Étape 3 : Re-packager le Modèle

```bash
# Linux/Mac
bash scripts/package_mar_docker.sh

# Windows
powershell -ExecutionPolicy Bypass -File scripts\package_mar.ps1
```

#### Étape 4 : Redémarrer TorchServe

```bash
# Option 1 : Redémarrage du service TorchServe uniquement
docker compose restart torchserve

# Option 2 : Redémarrage complet
docker compose down
docker compose up -d
```

#### Étape 5 : Valider le Nouveau Modèle

```bash
# Exécuter les tests de validation
bash scripts/smoke_test.sh
```

### Scénario 2 : Rollback à une Version Précédente

En cas de problème avec la nouvelle version :

#### Option A : Rollback Manuel Rapide

```bash
# 1. Restaurer l'ancienne archive
cp backup/yolo_v1.mar models/yolo.mar

# 2. Redémarrer TorchServe
docker compose restart torchserve

# 3. Vérifier le fonctionnement
curl http://localhost:8085/ping
```

#### Option B : Rollback Complet

```bash
# 1. Restaurer les anciens poids
cp backup/best_v1.pt models/weights/best.pt

# 2. Re-packager
bash scripts/package_mar_docker.sh

# 3. Redéployer
docker compose up -d --force-recreate torchserve
```

### Scénario 3 : Gestion Multi-Versions

TorchServe permet de charger plusieurs versions simultanément :

```bash
# Enregistrer une nouvelle version
curl -X POST "http://localhost:8081/models?url=yolo_v2.mar&model_name=yolo&initial_workers=1"

# Définir la version par défaut
curl -X PUT "http://localhost:8081/models/yolo/2.0/set-default"
```

---

## 🎁 Fonctionnalités Bonus

### Export ONNX pour Compatibilité Étendue

Le modèle a été exporté au format **ONNX** (`models/weights/best.onnx`) pour :
- ✅ Compatibilité multi-framework (TensorFlow, ONNX Runtime, etc.)
- ✅ Déploiement sur edge devices
- ✅ Optimisations spécifiques hardware

### Pipeline CI/CD Automatisé

Configuration GitLab CI dans `.gitlab-ci.yml` pour :
- ✅ Tests automatiques sur chaque commit
- ✅ Build automatique des images Docker
- ✅ Packaging automatisé des archives `.mar`
- ✅ Déploiement continu vers les environnements de staging/production

---

## 🐛 Dépannage

### Problème : Port déjà utilisé

**Erreur :**
```
Error starting userland proxy: listen tcp4 0.0.0.0:8000: bind: address already in use
```

**Solution :**
```bash
# Identifier le processus
netstat -ano | findstr :8000  # Windows
lsof -i :8000                 # Linux/Mac

# Arrêter le processus ou changer le port dans docker-compose.yml
```

### Problème : Modèle non chargé

**Erreur :**
```
Model yolo not found
```

**Solution :**
```bash
# Vérifier que le .mar existe
ls models/*.mar

# Re-packager le modèle
bash scripts/package_mar_docker.sh

# Redémarrer TorchServe
docker compose restart torchserve
```

### Problème : Out of Memory

**Solution :**
```yaml
# Augmenter la mémoire dans docker-compose.yml
services:
  torchserve:
    deploy:
      resources:
        limits:
          memory: 4G
```

---

## 📊 Monitoring et Logs

### Consulter les Logs

```bash
# Logs de tous les services
docker compose logs -f

# Logs d'un service spécifique
docker compose logs -f torchserve
docker compose logs -f api-gateway
```

### Métriques TorchServe

TorchServe expose des métriques Prometheus sur le port 8082 :

```bash
# Accéder aux métriques
curl http://localhost:8082/metrics
```

**Métriques clés :**
- `ts_inference_requests_total` : Nombre total de requêtes
- `ts_inference_latency_microseconds` : Latence d'inférence
- `ts_queue_latency_microseconds` : Temps d'attente en file

### API de Management TorchServe

```bash
# Lister les modèles chargés
curl http://localhost:8081/models

# Détails d'un modèle
curl http://localhost:8081/models/yolo

# Changer le nombre de workers
curl -X PUT "http://localhost:8081/models/yolo?min_worker=2&max_worker=4"
```

---

## 📚 Ressources et Documentation

### Documentation Officielle

- [TorchServe Documentation](https://pytorch.org/serve/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [YOLOv8 Ultralytics](https://docs.ultralytics.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### Tutoriels et Guides

- [TorchServe Model Archive](https://pytorch.org/serve/model_zoo.html)
- [Deploying YOLO with TorchServe](https://pytorch.org/serve/use_cases.html)

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créez une branche (`git checkout -b feature/amelioration`)
3. Committez vos changements (`git commit -m 'Ajout fonctionnalité'`)
4. Poussez vers la branche (`git push origin feature/amelioration`)
5. Ouvrez une Pull Request

---

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

## 👥 Auteur

**Chaima Massaoudi**

- GitHub: [@chaima-massaoudi](https://github.com/chaima-massaoudi)
- Projet: Déploiement d'un modèle CV YOLO avec TorchServe

---

## ⭐ Remerciements

- **Dr. Salah Gontara** - Enseignant du cours MLOps
- **Ultralytics** - YOLOv8
- **PyTorch Team** - TorchServe
- **FastAPI Team** - Framework API

---

**Fait avec ❤️ pour le cours MLOps 2025-26**