# Diseño y Construcción de Dashboard de Inteligencia de Negocios

Proyecto desarrollado en el marco del curso **Métodos Cuantitativos y Cualitativos para los Negocios** — Maestría en Administración de Organizaciones (ECACEN - Universidad Nacional Abierta y a Distancia **UNAD**).

## 1. Propósito del proyecto
Integrar técnicas de analítica descriptiva, análisis bibliométrico, procesamiento de lenguaje natural (NLP), modelado predictivo de series de tiempo y síntesis generativa con LLM para diagnosticar la concentración territorial y operativa de afiliaciones en salud y proyectar la adopción de **inteligencia artificial y prospectiva** en la toma de decisiones gerenciales.

## 2. Fuentes de datos y herramientas
- **Datos abiertos operativos:** Conjunto de datos de afiliados al sistema de salud en Colombia (`https://www.datos.gov.co/Salud-y-Protecci-n-Social/Poblaci-n-Base-de-Datos-nica-de-Afiliados-BDUA-del/d7a5-cnra/about_data`, muestra analizada de **1,000 registros** y **19,412** unidades acumuladas).
- **Literatura científica:** Metadatos de **Scopus** sobre *inteligencia artificial y prospectiva*.
- **Tecnologías utilizadas:** Python (`pandas`, `numpy`, `matplotlib`, `scikit-learn`, `statsmodels`, `transformers` con BERT y SmolLM2), R (`bibliometrix`), Google Colab y Google Drive.

## 3. Hallazgos principales del Dashboard
- **Registros analizados:** 1,000 filas (`19,412` de cantidad total acumulada; promedio de `19.41` y mediana de `3.00` por fila).
- **Departamento líder:** **ANTIOQUIA** (`3,540` unidades), encabezado por la combinación **ANTIOQUIA / MEDELLIN** (`2,557`).
- **Entidad con mayor volumen:** **COOSALUD EPS S.A.** (`4,454`).
- **Zona predominante:** **Urbana**.
- **Proyección de investigación (2027–2029):** Tendencia creciente sostenida tanto en el modelo estadístico de suavizamiento exponencial **Holt** (`356.0`, `422.0`, `488.0`) como en **Regresión Lineal** (`297.4`, `336.5`, `375.7`).

## 4. Estrategias de negocio propuestas
1. **Focalización territorial y equilibrio urbano-rural:** Concentrar capacidad operativa en los nodos de mayor demanda (**ANTIOQUIA/MEDELLIN**, **BOLIVAR/CARTAGENA**, **BOGOTA D.C.**) asegurando cobertura equitativa en zonas rurales y dispersas.
2. **Prospectiva organizacional asistida por IA:** Incorporar pronósticos de series de tiempo (estadísticos y Machine Learning) y análisis de sentimientos con NLP para anticipar variaciones de demanda.
3. **Gobierno de datos y automatización de reportes:** Estandarizar tableros ejecutivos y resúmenes automatizados con LLM para agilizar la gestión directiva.

## 5. Indicadores Clave de Desempeño (KPIs)

| Estrategia | KPI propuesto | Fórmula / Medición | Meta objetivo |
| :--- | :--- | :--- | :--- |
| **Focalización territorial** | Participación de cobertura en nodos clave y ruralidad | `(Registros atendidos en foco / Total registros) * 100` | Aumentar en **15%** la oportunidad de gestión en 6 meses |
| **Prospectiva con IA** | Adopción de pronósticos en planeación | `(Decisiones con soporte predictivo / Total planes) * 100` | Alcanzar **>= 70%** de adopción operativa |
| **Automatización analítica** | Tiempo de generación de reporte ejecutivo | Horas requeridas para consolidar KPIs y síntesis | Reducir en **40%** el tiempo de reporte periódico |

## 6. Estructura del repositorio
- `Copia_de_Diseño_y_construcción_de_dashboard_de_inteligencia_de_negocios.ipynb`: Cuaderno principal de Google Colab con el flujo completo (carga, KPIs, visualización, análisis con BERT, series de tiempo, síntesis con LLM, estrategias e indicadores).
- `README.md`: Documentación ejecutiva y técnica del proyecto.
