# Predicción de Sistemas a partir de Descripciones de Órdenes de Trabajo usando Regresión Logística

Este proyecto de Machine Learning tiene como objetivo predecir el sistema al que pertenece una orden de trabajo (OT) a partir de su descripción, utilizando un modelo de regresión logística.

---

## 📂 Estructura del proyecto
```text
ML_Logistico_Clasificacion_Sistema_OTs/
├── .venv/               # Entorno virtual (ignorado por Git)
├── data/                # Archivos de datos originales
├── notebooks/           # Notebooks de análisis y experimentación
├── src/                 # Código fuente del modelo y funciones auxiliares
├── requirements.in      # Dependencias directas del proyecto
├── requirements.txt     # Dependencias resueltas (generado con pip-tools)
├── README.md            # Este archivo
```

## ⚙️ Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu_usuario/ML_Logistico_Clasificacion_Sistema_OTs.git
   cd ML_Logistico_Clasificacion_Sistema_OTs
   ```

2. Crea y activa el entorno virtual:

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3. Instala las dependencias:

    ```bash
    pip install -r requirements.txt
    ```

## 🚀 Objetivo del modelo
- Entrada: Descripción textual de una orden de trabajo (OT).
- Salida esperada: Sistema al que corresponde la OT (clasificación).
- Modelo base: Regresión logística.

## 📌 Requisitos previos
- Python 3.9 o superior
- pip
- pip-tools (opcional, para compilar requirements.txt desde requirements.in)