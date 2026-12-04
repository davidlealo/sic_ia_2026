# PetRadar 🐾

Identificación de mascotas extraviadas comparando la foto de un avistamiento con un catálogo
de mascotas perdidas.

**Equipo:** Felipe Paimilla, Bastian Vega, Abraham Zapata, Carlos Concha, Debora Caceres, Carolina Pino.

## Enlaces

| Entregable | Dónde |
|---|---|
| Repositorio | https://github.com/Krl-oz/petradar |
| Prototipo | Web local: `python webapp.py` → http://localhost:7860 (instrucciones en el README del repositorio) |
| Presentación final | [presentacion_final.pptx](presentacion_final.pptx) |
| Informe final | Se agrega en esta carpeta antes del 10 de diciembre |

El repositorio incluye el código, los modelos entrenados, las fotos del catálogo y de
evaluación, y el dataset Stanford Dogs usado para el clasificador de razas, así que se puede
correr y reentrenar sin descargar nada aparte.

## Resumen

- **Problema:** quien ve un perro o gato que parece perdido no sabe si alguien lo está
  buscando, y la familia necesita pistas concretas: una foto, un lugar y una fecha.
- **Solución:** se aísla al animal con GrabCut y se calculan 8 descriptores clásicos de visión
  por computador (color HSV, paleta k-means, textura LBP, HOG, puntos AKAZE, momentos de Hu,
  patrón espacial y marcas claras) más una huella CNN (ResNet18). Una regresión logística
  entrenada con pares de fotos decide si dos fotos son del mismo animal y muestra las 3
  candidatas más parecidas. La raza se estima con una CNN local y se muestra como pista.
- **Modelo base:** histograma de color de la foto completa, sin aislar al animal.
- **Resultados:** `resultados_modelo.md` y `resultados_evaluacion.md` en el repositorio.

## Cómo correrlo

```bash
git clone https://github.com/Krl-oz/petradar.git
cd petradar
pip install -r requirements.txt
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
python webapp.py
```
