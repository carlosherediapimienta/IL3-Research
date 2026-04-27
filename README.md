# IL3-Research

Proyecto académico de introducción al modelado de curvas exponenciales con redes neuronales (MLP), desarrollado en el contexto del máster:

**Recerca experimental i clínica en microbiota i estratègies moduladores**  
**Universidad de Barcelona - Institut de Formació Contínua (IL3)**

## Objetivo del proyecto

Este repositorio muestra un flujo completo y reproducible para:

1. **Generar datos sintéticos** de una función exponencial: `y(t) = A e^{-kt} + C` con y sin ruido.
2. **Entrenar una MLP** (PyTorch) con pérdida L2 (MSE) y optimizador SGD para aproximar esa función.
3. **Evaluar resultados** visualmente y por métrica de error en entrenamiento/validación.

---

## Estructura del repositorio

- `01_generar_datos_exponencial.ipynb`  
  Genera el dataset sintético y exporta:
  - `exp_data_full.csv`
  - `exp_data_train.csv`
  - `exp_data_val.csv`

- `02_ajuste_mlp_exponencial.ipynb`  
  Carga los CSV anteriores, normaliza entradas, define una MLP (`1 -> 16 -> 16 -> 1`) y entrena con MSE + SGD.

- `requirements.txt`  
  Dependencias del proyecto.

---

## Clonar el repositorio

```bash
git clone https://github.com/carlosherediapimienta/IL3-Research.git
cd IL3-Research
```

## Crear entorno virtual e instalar requirements

### Linux / macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Windows
```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

## Cómo ejecutar

1. Activa el entorno virtual.
2. Ejecuta los notebooks en este orden:
  - 01_generar_datos_exponencial.ipynb
  - 02_ajuste_mlp_exponencial.ipynb

## Requisitos técnicos

Las versiones usadas están en `requirements.txt`:

- `numpy==1.26.4`
- `pandas==2.2.2`
- `matplotlib==3.8.4`
- `scipy==1.13.1`
- `torch==2.3.1`
- `jupyter==1.0.0`
- `ipykernel==6.29.4`

## Notas

- El código está preparado para ejecutarse en CPU.
- Para resultados reproducibles, se fijan semillas aleatorias en ambos notebooks.
- Si quieres probar otras configuraciones, puedes variar:
  - nivel de ruido (`noise_std`),
  - arquitectura de la MLP,
  - learning rate y número de épocas.
