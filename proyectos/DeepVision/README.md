# DeepVision — Sistema de Apoyo Diagnóstico en Retinopatía Diabética

Aplicación clínica y modelo de aprendizaje profundo basado en el ensamble **EfficientNetV2S + EfficientNetB3** con preprocesamiento de **Ben Graham**, **Test-Time Augmentation (TTA)** y regresión ordinal optimizada mediante **Quadratic Weighted Kappa (QWK = 0.8330)** para la clasificación de retinopatía diabética en 5 niveles de severidad.

## Archivos de la Carpeta

- `deepvision-app-final.ipynb`: Notebook principal con el ensamble, seguimiento en SQLite, generación de informes en PDF e interfaz interactiva en Gradio.
- `SIC IA - Informe Final - DeepVision.docx.pdf`: Informe técnico del proyecto.
- `SIC IA - Plan de Acción - DeepVision.pdf`: Planificación.
- `SIC IA - Presentación - DeepVision.pptx.pdf`: Presentación ejecutiva.
- `WSB - Carta Gantt - DeepVision.pdf`: Cronograma de trabajo del equipo.

## Cómo Ejecutar el Notebook en Kaggle
> ⚠️ **Advertencia importante:** Asegúrate de tener **Internet activado** en Kaggle (**Settings > Turn on internet**; en tu captura aparece *Turn off internet* cuando ya está activo). Si está desactivado, fallará la instalación de librerías (`pip`) y no se podrá generar el enlace público de Gradio.
> 
1. Descarga `deepvision-app-final.ipynb` e impórtalo en **Kaggle Notebooks** (`File > Import Notebook`).
2. En el panel derecho (**Input > + Add Input**), selecciona la pestaña/filtro **Datasets**, busca **`Basemodelo`** y **`Basemodelo6`**, agrégalos con el botón **`+`**.
3. No requiere GPU obligatoria para ejecutar la aplicación (funciona en el entorno estándar de Kaggle; solo es opcional si se realizan entrenamientos pesados o lotes extensos).
4. Ejecuta las celdas en orden (**Run All**) para iniciar la interfaz de **Gradio**, revisar métricas y generar reportes en PDF.
