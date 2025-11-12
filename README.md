# 🧠 FinSight AI  
### Sistema local de análisis financiero automatizado con IA distribuida

![FinSight AI Architecture](A_2D_digital_diagram_displays_a_local_computing_ar.png)

---

## 📘 Descripción General

**FinSight AI** es un ecosistema de inteligencia artificial local diseñado para **recopilar, analizar y resumir información financiera global** de manera automática.  

Aprovecha una arquitectura distribuida con múltiples GPUs y máquinas interconectadas para:

- Recolectar **noticias económicas y datos financieros** de fuentes confiables.  
- Analizar **indicadores macroeconómicos** configurables (inflación, desempleo, PIB, tasas, etc.).  
- Generar **informes diarios automáticos** con resúmenes generados por IA.  
- Publicar los resultados en un **blog o panel web interactivo**.  
- Llevar un **seguimiento histórico de inversiones personales**, correlacionando resultados con eventos económicos.

Todo el sistema se ejecuta **de forma completamente local**, garantizando privacidad, velocidad y control total.

---

## 🧩 Objetivos del Proyecto

- Automatizar la recolección, análisis y resumen de noticias financieras.  
- Construir un sistema modular y escalable basado en hardware local.  
- Permitir la activación o desactivación dinámica de indicadores económicos.  
- Desarrollar una interfaz web con reportes, dashboards y control de IA.  
- Crear un historial visual y analítico de rendimiento financiero personal.  

---

## ⚙️ Arquitectura del Sistema

### 🖥️ **Node Core AI (PC Principal)**
**Hardware:**
- AMD Ryzen 5 5600X  
- 64 GB RAM  
- 1.5 TB NVMe (1 TB + 500 GB)  
- RTX 5060 Ti (16 GB) + RTX 3070 (8 GB)  
- PSU 850W 80+ Gold  

**Rol:**
- Núcleo de procesamiento de IA (modelos LLM locales)  
- Base de datos principal (PostgreSQL / SQLite)  
- Orquestación de tareas (n8n / cron jobs / Python)  
- API backend (FastAPI / Flask)

---

### 🧮 **Node Data Storage (PC Media)**
**Hardware:**
- AMD Ryzen 5 2600  
- 16 GB RAM  
- NVMe 128 GB (sistema) + HDD 1 TB + HDD 4 TB  
- PSU Thermaltake 600W 80+ Gold  

**Rol:**
- Nodo de scraping y almacenamiento  
- Limpieza y preprocesamiento de datos  
- Servidor de respaldo / NAS local  
- Sincronización con nodo principal vía SSH o Syncthing

---

### 💻 **Node Web Dashboard (Laptop)**
**Hardware:**
- Intel i7 9ª generación  
- 32 GB RAM  
- NVMe 2 TB  
- RTX 2060 Laptop Edition  

**Rol:**
- Panel web interactivo (Next.js / React + Tailwind)  
- Publicación automática de reportes diarios  
- Visualización de indicadores e inversiones  
- Control remoto del sistema mediante API  

---

## 🔄 Flujo de Trabajo Diario

1. **Scraping (Node Data Storage):** recolecta noticias e indicadores desde APIs y fuentes.  
2. **Análisis (Node Core AI):** la IA procesa y resume la información, generando un informe estructurado.  
3. **Publicación (Laptop):** el informe se transforma en Markdown/HTML y se publica en el blog.  
4. **Tracking:** las inversiones personales se actualizan y correlacionan con indicadores.  

---

## 🧰 Tecnologías Principales

| Área | Tecnologías |
|------|--------------|
| **Lenguaje base** | Python 3.11 |
| **Scraping** | Requests, BeautifulSoup, Playwright |
| **IA Local** | Ollama, vLLM, DeepSeek, Llama 3 |
| **Machine Learning** | PyTorch, scikit-learn, TensorFlow |
| **Automatización** | n8n, Celery, cron jobs |
| **Backend** | FastAPI, Flask |
| **Frontend** | Next.js, React, Tailwind CSS |
| **Base de datos** | PostgreSQL, SQLite |
| **Contenedores** | Docker, Docker Compose |
| **Monitoreo** | Prometheus, Grafana |
| **Sincronización** | Syncthing, Rclone, rsync |

---

## 🧱 Instancias de Desarrollo

### **Fase 1 — Prototipo Local**
**Objetivo:**  
Construir el núcleo básico del sistema: scraping, IA local y generación de reportes.

**Componentes:**  
- Python (Requests, BeautifulSoup, Pandas)  
- Ollama / vLLM para análisis de texto  
- SQLite como base de datos ligera  
- Cron para ejecución automática  
- Reportes en Markdown / PDF  

---

### **Fase 2 — Arquitectura Modular**
**Objetivo:**  
Separar scraping, análisis IA y almacenamiento en módulos independientes.

**Componentes:**  
- Docker + Docker Compose  
- FastAPI para comunicación interna  
- PostgreSQL como base de datos principal  
- Orquestador (n8n / Celery + Redis)  
- Gestión multi-GPU con PyTorch  

---

### **Fase 3 — Distribución Multinodo**
**Objetivo:**  
Conectar tus tres equipos en una red local distribuida.

**Componentes:**  
- REST API (FastAPI) + autenticación JWT  
- rsync / Syncthing para sincronización  
- WireGuard VPN para acceso remoto seguro  
- Prometheus + Grafana para monitoreo  

---

### **Fase 4 — Interfaz y Panel Web**
**Objetivo:**  
Crear una interfaz gráfica interactiva y control de indicadores.

**Componentes:**  
- Next.js + React + Tailwind CSS  
- Gráficos con Chart.js / Recharts / Plotly  
- FastAPI + Nginx (reverse proxy)  
- JSON editable de indicadores  
- Autenticación OAuth2 / JWT  

---

### **Fase 5 — IA Analítica y Predictiva**
**Objetivo:**  
Agregar inteligencia de correlación y predicción.

**Componentes:**  
- PyTorch / scikit-learn / Prophet / ARIMA  
- Fine-tuning local (LoRA / PEFT)  
- FinBERT / BERT para análisis de sentimiento  
- DVC + SQLAlchemy para control de datasets  

---

### **Fase 6 — Automatización Total y Colaboración**
**Objetivo:**  
Transformar FinSight AI en una plataforma autónoma y replicable.

**Componentes:**  
- Docker image + GitHub Container Registry  
- GitHub Actions / Jenkins (CI/CD)  
- Integraciones: TradingView API, Binance, Alpaca Markets  
- Publicación externa (Ghost CMS / Notion / WordPress API)  
- Roles multiusuario, WebSockets, cifrado AES  

---

## 🗺️ Roadmap

| Etapa | Descripción |
|--------|--------------|
| 🩻 | Construcción del prototipo local |
| ⚙️ | Modularización con Docker |
| 🧮 | Expansión multinodo (3 equipos) |
| 🌐 | Panel web e indicadores configurables |
| 🧠 | Implementación de IA predictiva |
| ☁️ | Automatización total y contenedores reproducibles |

---

## 📈 Futuras Mejoras

- **Cluster GPU colaborativo:** conectar múltiples nodos externos a tu red.  
- **Modelos multimodales:** análisis de gráficos financieros y PDFs.  
- **Agente financiero:** razonamiento automático sobre decisiones de mercado.  
- **Integraciones financieras:** conexión directa a APIs de brokers e índices.  
- **Panel multiusuario:** perfiles (analista, inversor, invitado).  
- **Visualizaciones avanzadas:** dashboards 3D y análisis interactivo.  
- **Modo autosupervisado:** aprendizaje continuo basado en predicciones previas.  
- **Optimización energética:** suspensión automática de nodos inactivos.  

---

## 🔐 Ventajas Clave

- 100 % **local y privado**, sin dependencia de la nube.  
- **Escalable**, modular y reproducible con Docker.  
- **Automatizado**, ejecuta reportes y análisis sin intervención.  
- **Ecológico y eficiente**, reutiliza recursos locales.  
- **Enfocado en inteligencia económica real.**

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.  
Puedes modificar, reutilizar o redistribuir el código con atribución al autor original.

---

## ✨ Autor

**Julio Morales**  
Proyecto independiente — Data Science & AI Infrastructure Enthusiast.  
📍 Bergen County, NJ  
💻 [GitHub](#) | [LinkedIn](#) | [YouTube (VCD)](#)

---
