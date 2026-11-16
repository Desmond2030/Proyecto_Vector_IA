<!-- ESTADO_ARCHIVO: EN_MODIFICACION -->

# Proyecto 2: VectorIA — Asistente Inteligente para la Vigilancia del Dengue en Costa Rica

**Curso:** BD-151 Inteligencia Artificial Aplicada — Colegio Universitario de Cartago

**Profesor:** Osvaldo González Chaves

**Año:** 2026

## Integrantes

| Nombre | Carné | Correo |
| --- | --- | --- |
| Desmond Akin Bermúdez Rodríguez | 305270891 | 305270891@cuc.cr |

## Descripción y estado actual

VectorIA integra tres modelos: una CNN para identificar la categoría del mosquito en una fotografía, una red recurrente SimpleRNN/GRU para pronosticar casos de dengue durante cuatro semanas y una ANN multiclase para recomendar una acción a partir de ambas salidas y del contexto climático.

La app Streamlit y la API FastAPI ya ejecutan el flujo conjunto con los artefactos configurados. La interfaz conserva cuatro páginas: **Inicio, Exploración, Predicción y Evaluación**. Las métricas se calculan desde la API, se guardan con la identidad del modelo y se consultan desde Inicio. No existen páginas separadas de Lotes o Modelos ni inferencia por lotes.

**«Herramienta de apoyo a la vigilancia; no diagnostica dengue en personas».**

El proyecto deriva de «Proyecto ANN en WSL», pero la app y la API actuales están adaptadas a VectorIA. El mapa cantonal no está integrado en estas cuatro páginas; existe un archivo exploratorio en `notebooks/mapa_calor_completo.html`.

El enunciado académico **VectorIA.pdf**, proporcionado por el desarrollador, es una referencia externa. Los datos y sus limitaciones se describen en [LEEME_datos.md](data/raw/LEEME_datos.md). Las metas del enunciado se distinguen de los resultados calculados que se presentan aquí.

## Flujo de predicción

1. **Seleccionar modelos y escaladores.** En Predicción se eligen artefactos de `models/` o se cargan archivos propios. La configuración técnica secundaria está en un desplegable.
2. **Elegir la imagen.** Se admite una fotografía cargada o una muestra del proyecto. La CNN devuelve el nombre del archivo y la categoría identificada: `aegypti`, `albopictus`, `anopheles` o `culex`. La interfaz presenta nombres como Aedes aegypti y Aedes albopictus.
3. **Elegir ubicación y fecha.** La RNN recupera del Parquet procesado las **26 semanas consecutivas** hasta esa fecha, prepara las **29 variables** en el orden entrenado y devuelve **cuatro pronósticos semanales en casos**, después de invertir el escalado.
4. **Completar cinco campos manuales.** Umbral endémico de cuatro semanas, lluvia acumulada de 14 días, temperaturas máxima y mínima y humedad.
5. **Generar la recomendación.** La ANN combina esos cinco valores con la suma de los cuatro pronósticos y el indicador de Aedes aegypti. Solo `aegypti` produce `aegypti_detectado = 1`; las demás categorías producen `0`.

La ANN recibe exactamente estas siete entradas, en orden:

```text
casos_pred_4sem, casos_umbral_endemico, lluvia_14d_mm,
temp_max, temp_min, humedad, aegypti_detectado
```

Un único envío ejecuta CNN → RNN → ANN. Los resultados aparecen separados por modelo, junto con un resumen y descarga CSV. El usuario no introduce manualmente el historial ni sobrescribe la detección o el pronóstico. Si una etapa falla, se conservan los resultados disponibles y se explica por qué no puede completarse la recomendación.

La ANN es un **clasificador multiclase de acciones**, mientras que la RNN realiza la regresión temporal. Sus clases son `monitoreo_normal`, `eliminacion_criaderos`, `fumigacion_focalizada` y `alerta_sanitaria`.

## App Streamlit

| Página | Color | Responsabilidad |
| --- | --- | --- |
| Inicio | Verde | Presentación, datos académicos y métricas vigentes de los tres modelos. |
| Exploración | Ámbar | Datos procesados, filtros, tablas, gráficos Altair y galería por conjunto y especie. |
| Predicción | Azul | Selección o carga de modelos y escaladores, imagen, contexto y resultados conjuntos. |
| Evaluación | Violeta | Evaluaciones por modelo, detalle de resultados e historial. |

Exploración incluye barras, histogramas, cajas, dispersión, Pearson y Spearman, codificación de categorías con dummies y asociaciones mixtas mediante V de Cramér y eta. Las transformaciones son copias de sesión descargables; no alteran los datos que utiliza Predicción.

La navegación usa cuatro enlaces nativos en el encabezado, con distribución de dos columnas en pantallas pequeñas. Los estilos contemplan tema claro y oscuro, textos largos y ajuste de columnas. Se verificó la ejecución de las cuatro páginas y los formularios; la revisión visual directa en navegador quedó pendiente por una limitación de la herramienta de inspección.

Los datos académicos se mantienen en [app/proyecto.json](app/proyecto.json). Más detalles en [app/Specs.md](app/Specs.md).

## Datos

Los originales se conservan en `data/raw/`. La aplicación lee los Parquet existentes de **`data/proceced/archivos_parquet/`**; se mantiene la grafía actual del directorio. Al serializarlos, la API recupera explícitamente `fecha_inicio_semana` cuando está almacenada como índice.

| Archivo original | Naturaleza | Contenido y uso |
| --- | --- | --- |
| `vectoria_dengue_nacional_real.csv` | Real | 574 semanas nacionales de casos y clima (2014–2024); serie del pronóstico nacional. |
| `vectoria_acciones.csv` | Mixto | 2.060 filas: 412 semanas y cinco escenarios por semana. Base real; detección, pronóstico de entrada y etiquetas simulados. |
| `vectoria_casos_cantonal_anual_real.csv` | Real | 422 filas, 71 cantones (2013–2018). Para comparación relativa; su suma no coincide con el total nacional. |
| `vectoria_dengue_semanal.csv` | Sintético | 4.382 filas provinciales (2014–2025). No representa cifras oficiales. |

Los casos nacionales proceden de OPS/PAHO vía OpenDengue y el clima de NASA POWER, según el diccionario del paquete académico. Las muestras de la interfaz se leen de `data/raw/Imagenes/{train,val,test}/{especie}/`. También existen derivados visuales en `data/proceced/Imagenes/`.

El clasificador activo usa cuatro categorías, incluida `anopheles`. Esta categoría no se sustituye por `albopictus`. El orden configurado de clases debe coincidir con las salidas del modelo y con las etiquetas del entrenamiento.

Las etiquetas académicas de acciones se generaron con estas reglas, en orden:

1. Casos previstos mayores que dos veces el umbral: alerta sanitaria.
2. Casos previstos mayores que el umbral y Aedes aegypti detectado: fumigación focalizada.
3. Lluvia de 14 días mayor que 80 mm y temperatura máxima mayor que 27 °C: eliminación de criaderos.
4. En otro caso: monitoreo normal.

El diccionario declara un 3 % de ruido en las etiquetas. Durante la inferencia, la recomendación procede de la ANN; estas reglas describen el origen del dataset y no sustituyen al modelo.

## Modelos y configuración activa

Configuración consultada el **16 de noviembre de 2026**, guardada en [api/configuracion.json](api/configuracion.json):

| Modelo | Artefacto activo | Escaladores asociados |
| --- | --- | --- |
| CNN | `models/CNN_Models/Img_classify/CNN_Vector_Clasification_9.keras` | Normalización interna del modelo. |
| GRU nacional | `models/RNN_Models/checkpoints/GRU_nacional.keras` | `models/scalers/x_scaler_GRU_RNN_Model` y `models/scalers/y_scalerGRU_RNN_Model`. |
| ANN | `models/ANN_Models/Acciones/checkpoints/ann_acciones.keras` | `models/scalers/ANN_scaler`. |

La RNN utiliza población, cuatro variables climáticas actuales y seis rezagos de cada variable climática: 29 entradas por semana. `casos_dengue` es el objetivo, no una entrada adicional.

La API reutiliza `src/Modelo_CNN.py`, `Modelo_ANN.make_prediction` y las clases de `src/Modelo_RNN_GRU.py`, incluidos sus métodos de evaluación. No entrena modelos ni vuelve a ajustar escaladores.

Se comprueban columnas, orden y dimensiones. La asociación entre modelo, serie y escaladores originales es explícita: los artefactos nacionales y provinciales no se consideran intercambiables. Se admiten escaladores sin extensión. El `models/scaler.pkl` del proyecto anterior queda excluido por incompatibilidad. Si falta un artefacto necesario, el modelo correspondiente queda pendiente.

## Métricas calculadas

Resultados de las evaluaciones guardadas el **16 de noviembre de 2026**, correspondientes a los artefactos activos anteriores. Son evaluaciones de validación; no representan una comparación completa entre todas las arquitecturas ni una evaluación final sobre prueba.

| Modelo | Conjunto evaluado | Resultado |
| --- | --- | --- |
| CNN propia | 4.000 imágenes de `val`: 1.000 por categoría | Accuracy **58,08 %** · F1 macro **0,5718** |
| GRU nacional | 86 ventanas del último 20 % de fechas de la serie nacional | MAE **347,43** · RMSE **426,71** casos |
| ANN de acciones | 415 registros del último 20 % de fechas, con escenarios agrupados por semana | Accuracy **87,47 %** · F1 macro **0,7505** · Precision macro **0,8600** · Recall macro **0,7020** |

### Pronóstico por horizonte

MAE y RMSE están expresados en casos:

| Horizonte | MAE | RMSE |
| --- | --- | --- |
| Semana 1 | 335,53 | 409,50 |
| Semana 2 | 336,25 | 419,24 |
| Semana 3 | 357,44 | 436,06 |
| Semana 4 | 360,50 | 441,29 |

### ANN por clase

Precision, recall y F1 se expresan entre 0 y 1:

| Acción | Precision | Recall | F1 | Registros |
| --- | --- | --- | --- | --- |
| `monitoreo_normal` | 0,8667 | 0,4815 | 0,6190 | 27 |
| `eliminacion_criaderos` | 1,0000 | 0,5667 | 0,7234 | 30 |
| `fumigacion_focalizada` | 0,6731 | 0,8140 | 0,7368 | 43 |
| `alerta_sanitaria` | 0,9003 | 0,9460 | 0,9226 | 315 |

La CNN se evaluó sobre todas las 4.000 imágenes disponibles en `val`. La ANN utiliza el último 20 % de fechas, manteniendo juntos los escenarios de cada semana. La RNN genera ventanas de 26 semanas de entrada y cuatro de salida íntegramente dentro del último 20 % de fechas de la ubicación seleccionada; esta evaluación incluyó las 86 ventanas disponibles. Los escaladores se reutilizan sin ajustarlos a la evaluación.

### Persistencia y actualización

[api/evaluaciones.json](api/evaluaciones.json) conserva las métricas, fecha, muestra, conjunto y una identidad calculada a partir de la configuración y del contenido del modelo y sus escaladores. Cada evaluación nueva actualiza automáticamente el resumen de Inicio para ese artefacto activo. Consultar una evaluación antigua no cambia ese resumen y los resultados persisten tras reiniciar.

Si cambia el modelo o su configuración y no existe una evaluación correspondiente, Inicio muestra el estado pendiente. No se importan métricas manualmente ni se deducen porcentajes del nombre de un archivo.

**Estas tablas son una fotografía documental de la fecha indicada.** La app consulta las métricas vigentes en la API; el README requiere una actualización documental posterior para reflejar nuevas evaluaciones.

### Interpretación y comparaciones pendientes

- La CNN activa tiene F1 macro de 0,5718, por debajo de la meta académica de 0,85. La evaluación presentada no compara esta CNN con MobileNetV2.
- La ANN alcanza 87,47 % de accuracy, pero su recall macro es 0,7020 y varias clases presentan recall inferior a 0,85. La accuracy por sí sola no demuestra cumplimiento de la meta de precision y recall.
- El error de la GRU debe contrastarse con SimpleRNN y con el baseline estacional sobre las mismas fechas y horizontes antes de justificar la selección final.

La disponibilidad de otros checkpoints o salidas de notebooks no los convierte en los modelos activos ni en resultados comparables con estas tablas.

## API REST

FastAPI centraliza la lectura de datos, carga de artefactos, predicción y evaluación. Streamlit consume sus respuestas sin cargar los modelos directamente.

| Método | Endpoint | Uso |
| --- | --- | --- |
| GET | `/health` | Estado de API y disponibilidad de cada modelo. |
| GET | `/artefactos` | Inventario de modelos, escaladores y datos procesados. |
| GET / PUT | `/configuracion` | Consultar o aplicar modelos, escaladores y serie; obtener revisión e identidades. |
| GET | `/datos` | Listar Parquet o consultar filas y columnas mediante `nombre`. |
| GET | `/imagenes` y `/imagen` | Listar muestras por conjunto/especie y recuperar una imagen. |
| POST | `/files/{tipo}` | Cargar un modelo o escalador; cuerpo binario y parámetro `nombre`. |
| POST | `/datasets/prepare` | Transformar una copia de los datos de exploración. |
| POST | `/datasets/correlaciones` | Correlaciones numéricas, con dummies o asociaciones mixtas. |
| POST | `/predict/flujo` | Una observación: imagen, fecha, ubicación, contexto y revisión de configuración. |
| POST | `/evaluate` | Calcular y guardar la evaluación del modelo seleccionado. |
| GET | `/evaluaciones` | Historial y últimas evaluaciones de los modelos activos. |

La respuesta de predicción contiene `cnn`, `rnn`, `ann`, `errores`, `artefactos` y `entrada_modelos`, además de fecha y ubicación. Las operaciones usan la revisión de configuración para detectar cambios entre la preparación y el envío.

Documentación interactiva: [http://localhost:8000/docs](http://localhost:8000/docs). Contratos y detalles en [api/Specs.md](api/Specs.md). Los endpoints individuales propuestos inicialmente por el enunciado se integraron en `/predict/flujo`.

## Estructura del proyecto

```text
Proyecto_VectorIA/
├── README.md
├── AGENTS.md
├── requirements.txt
├── USO_DE_IA.md
├── Proyect_Context/
├── .Vector_IA_wsl/                  # Entorno local WSL
├── data/
│   ├── raw/                        # CSV, diccionario e imágenes originales
│   └── proceced/
│       ├── archivos_parquet/       # Datos que consulta la API
│       └── Imagenes/               # Derivados del procesamiento visual
├── notebooks/
│   ├── 1_Preprocesado_Img.ipynb
│   ├── 2_EDA_CSV.ipynb
│   ├── 2_EDA_Img.ipynb
│   ├── 3_Modelo_CNN.ipynb
│   ├── 3_Modelo_RNN_GRU.ipynb
│   ├── 3_Modelo_ANN.ipynb
│   └── mapa_calor_completo.html
├── src/
│   ├── Modelo_CNN.py
│   ├── Modelo_RNN_GRU.py
│   ├── Modelo_ANN.py
│   ├── Tabular_Data_Loader.py
│   ├── Tabular_Data_Processor.py
│   └── Graficos.py
├── models/
│   ├── CNN_Models/
│   ├── RNN_Models/
│   ├── ANN_Models/
│   └── scalers/
├── api/
│   ├── main.py                     # Rutas FastAPI
│   ├── schemas.py                  # Contratos de entrada
│   ├── loaders.py                  # Datos y archivos
│   ├── datasets.py                 # Preparación y asociaciones
│   ├── model_adapter.py            # Adaptación de clases de src
│   ├── predict.py                  # Flujo conjunto
│   ├── evaluation.py               # Cálculo y persistencia de métricas
│   ├── configuracion.json
│   └── evaluaciones.json
└── app/
    ├── Home.py                     # Entrada y navegación
    ├── run.py                      # Inicio local de servicios
    ├── client.py                   # Cliente HTTP de la API
    ├── ui.py
    ├── datasets.py
    ├── results.py
    ├── proyecto.json
    ├── assets/
    └── pages/
        ├── 0_Inicio.py
        ├── 1_Exploracion.py
        ├── 2_Prediccion.py
        └── 3_Evaluacion.py
```

El árbol resume los componentes utilizados; no enumera todos los experimentos o artefactos existentes. Las cargas desde la interfaz se guardan en `api/archivos/`.

## Entorno e instalación

Entorno principal: **WSL2 / Ubuntu-24.04**, raíz `/home/hadoop/CUC/IA_Aplicada/Proyecto_VectorIA`. El entorno local `.Vector_IA_wsl` utiliza Python 3.12.3. El comentario de Python 3.11 en `requirements.txt` está pendiente de conciliación.

Para preparar dependencias cuando corresponda, desde WSL:

```bash
cd /home/hadoop/CUC/IA_Aplicada/Proyecto_VectorIA
source .Vector_IA_wsl/bin/activate
python --version
python -m pip install -r requirements.txt
```

La app utiliza Streamlit, Altair y requests; la API usa FastAPI, Uvicorn y Pydantic; los modelos utilizan TensorFlow/Keras y scikit-learn. Los datos tabulares utilizan pandas y PyArrow. El entorno utilizado para la comprobación dispone de Streamlit 1.66.1.

`requirements.txt` no fija versiones exactas ni declara Altair de forma directa. OpenCV y Plotly, contemplados en el stack académico, tampoco están declarados. La ejecución comprobada en el entorno existente no equivale a validar una instalación limpia. Esta actualización no instala paquetes ni cambia dependencias.

Los notebooks se abren en VS Code conectado a WSL con el intérprete del proyecto. La API consume artefactos guardados: no es necesario reentrenar para iniciar la app. El nombre del kernel no garantiza disponibilidad de GPU.

## Ejecución local

Desde la raíz del proyecto, iniciar ambos servicios con:

```bash
.Vector_IA_wsl/bin/python -B app/run.py
```

Abrir [http://127.0.0.1:8501](http://127.0.0.1:8501). El lanzador utiliza el puerto 8000 para la API y 8501 para Streamlit, inicia la interfaz con tema claro y termina los procesos que él mismo creó al cerrarse con Ctrl+C. Si 8501 ya está ocupado, debe cerrarse la instancia anterior.

Como alternativa, ejecutar en terminales separadas:

```bash
.Vector_IA_wsl/bin/python -B -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

```bash
.Vector_IA_wsl/bin/python -B -m streamlit run app/Home.py --server.address 127.0.0.1 --server.port 8501
```

La API se utiliza con un único worker. Para apuntar Streamlit a otra dirección de API, definir `VECTORIA_API_URL` antes de iniciar la app por separado. El inicio local no necesita habilitar un túnel público.

Una vez abierta la app: consultar Inicio, revisar datos en Exploración, aplicar modelos y completar el contexto en Predicción, y utilizar Evaluación para recalcular las métricas. Las evaluaciones completas de imágenes pueden tardar varios minutos.

## Alcance de la comprobación y entrega académica

Se ejecutaron el flujo real con detección positiva y negativa de Aedes aegypti, los formularios de predicción y evaluación y las cuatro páginas. Se comprobó que una evaluación nueva actualiza Inicio y queda guardada. No se añadieron archivos de pruebas. La comprobación funcional no sustituye la revisión visual pendiente en diferentes tamaños de pantalla.

Quedan por consolidar para la entrega la comparación de arquitecturas sobre particiones equivalentes, el baseline estacional, la integración del mapa cantonal si se mantiene ese requisito y el informe técnico. No se declara cumplimiento de metas solo por disponer de modelos guardados.

El enunciado establece F1 macro >= 85 % para la comparación CNN/MobileNetV2, MAE y RMSE frente al baseline para las redes recurrentes y precision/recall >= 85 % para la ANN, declarando el promedio y el detalle por clase. La rúbrica asigna modelos 40 %, producto 30 %, documentación 20 % e innovación 10 %. Las fechas originales son checkpoint el 2 de noviembre y entrega el 9 de noviembre, en el contexto del curso 2026.

Los resultados de escenarios y recomendaciones son académicos. Debe mantenerse la distinción entre datos reales, entradas simuladas y series sintéticas al interpretar las métricas y presentar el proyecto.
