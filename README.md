# 📊 Memoria de Cálculo – Productividad de Perforación

Aplicación interactiva desarrollada con **Streamlit** para el cálculo de productividad y costos en perforación minera. Incluye modelos empíricos, gráficas de sensibilidad y **simulación Monte Carlo** para análisis de incertidumbre.

**Autor:** Capacoila Quispe Luisinho  
**Docente:** Apaza Chino Julian  
**Universidad:** Nacional del Altiplano Puno – Facultad de Ingeniería de Minas  
**Año:** 2026

---

## 🚀 Características principales

- Cálculo de **velocidad de penetración (VP)** mediante 5 métodos empíricos (campo, Praillet 1978, Bernaola 1985, Bauer & Calder 1967, Bauer 1971).
- Indicadores clave de productividad:
  - Velocidad efectiva (m/h)
  - Metros por guardia (m/guardia)
  - Número de taladros por guardia
- Análisis de costos:
  - Costo horario total
  - Costo por metro (operativo, consumibles, total)
  - TDC (Total Drilling Cost)
- Gráficas interactivas:
  - Nomograma VP vs resistencia a compresión
  - Comparación de métodos empíricos
  - Sensibilidad de la productividad a VP, DM y factor de utilización
  - Análisis de costos y tiempos de ciclo
  - Tabla de rendimientos típicos por tipo de perforadora
- **Simulación Monte Carlo** (nuevo):
  - Incertidumbre en VP, disponibilidad mecánica (DM), factor de utilización (U) y UCS de la roca.
  - Distribuciones (normal truncada) y estadísticas (media, P10, P50, P90).
  - Histogramas de metros/guardia y costo por metro.
  - Cálculo de probabilidades de cumplir umbrales definidos por el usuario.
- Exportación de resultados a **CSV y JSON**.

---

## 🧰 Requisitos previos

- Python 3.8 o superior
- pip (administrador de paquetes)

---

## 📦 Instalación

1. Clonar o descargar el repositorio.
2. Instalar las dependencias:

```bash
pip install -r requirements.txt