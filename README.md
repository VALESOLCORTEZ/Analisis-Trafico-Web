# Analisis-Trafico-Web
Análisis exploratorio (EDA) y pipeline ETL en Python sobre el flujo vehicular en Córdoba. Identificación de patrones para optimizar la movilidad y semaforización urbana.
# Análisis de Flujo Vehicular y Congestión Urbana - Ciudad de Córdoba

**Proyecto Integrador (ABP) - Módulo Analista | T.S. Ciencia de Datos e Inteligencia Artificial**

## Resumen del Proyecto
Este proyecto analiza el comportamiento del flujo vehicular y la congestión en los principales corredores de la ciudad de Córdoba. Frente a los crecientes desafíos de movilidad urbana, el objetivo principal es transformar datos crudos provenientes de sensores y registros viales en información estratégica. El análisis busca identificar patrones de movilidad condicionados por factores climáticos, temporales e incidentes, ofreciendo una base sólida para autoridades municipales y equipos técnicos de planificación urbana orientados a optimizar el tránsito local.

- **Volumen de Datos:** Análisis sobre un conjunto depurado de 612 registros, seleccionando 8 variables principales de un total de 17.
- **Herramientas Utilizadas:** Python (Pandas, Matplotlib/Seaborn), Google Colab, Técnicas de ETL y Análisis Exploratorio de Datos (EDA).

---

## Objetivos de la Investigación

**Objetivo General:** Analizar la dinámica del tráfico urbano para identificar patrones de congestión y su relación con factores externos.

**Objetivos Específicos:**
- Determinar la asimetría y el impacto de los valores atípicos en las métricas de velocidad y flujo.
- Identificar barrios y corredores con niveles recurrentes de alta congestión.
- Analizar la relación empírica entre las condiciones climáticas y la velocidad promedio de circulación.
- Evaluar el efecto cuantitativo de los incidentes viales sobre las demoras adicionales.

---

## Metodología y Procesamiento (ETL)

Para garantizar la calidad de la información, se aplicaron técnicas rigurosas de extracción, transformación y limpieza de datos (ETL):
- **Limpieza e Imputación:** Eliminación de inconsistencias y tratamiento de valores nulos para consolidar una base confiable de 612 registros operativos.
- **Tratamiento de Outliers:** Identificación y corrección de valores atípicos que distorsionaban las métricas de velocidad y flujo vehicular.
- **Normalización:** Estandarización de variables categóricas (barrios, condiciones climáticas, niveles de congestión) para facilitar el cruce de datos y las tablas de frecuencia.

---

## Hallazgos Clave e Insights Analíticos

A través del Análisis Exploratorio de Datos (EDA) descriptivo, se validaron las siguientes hipótesis:

1. **Métricas de Circulación:** La velocidad promedio general es de 31,69 km/h, con una mediana de 33,6 km/h. La demora adicional promedio por recorrido se sitúa en 1,72 minutos, evidenciando retrasos moderados habituales con picos de hasta 4,3 minutos en situaciones críticas.
2. **Impacto Climático:** Se comprobó la influencia del clima en la movilidad. Las velocidades medias variaron entre 30,91 km/h (llovizna, generando la mayor ralentización) y 32,14 km/h (lluvia y cielo nublado). 
3. **Niveles de Congestión:** El 27,6% de los eventos analizados presentaron condiciones severas de circulación (14,7% nivel alto y 12,9% nivel crítico). El 72,4% restante se distribuyó entre niveles bajos (35,8%) y moderados (36,6%).
4. **Impacto Territorial:** El fenómeno no es homogéneo. Sectores clave como Barrio Centro y Nueva Córdoba concentran significativamente los eventos de congestión elevada, confirmando la vulnerabilidad de estas zonas durante los períodos de mayor demanda.
5. **Incidentes Viales:** La presencia de accidentes u obras en la vía incrementa sustancialmente los tiempos de desplazamiento frente al escenario de flujo libre.

---

## Aplicaciones de Negocio y Verticales Comerciales

Este análisis descriptivo sienta las bases para el desarrollo de soluciones tecnológicas de alto impacto:

- **Monitoreo Inteligente:** Desarrollo de un *dashboard* en tiempo real para que los operadores municipales puedan detectar congestiones y actuar de manera preventiva.
- **Semaforización Adaptativa:** Integración de mecanismos de ajuste dinámico de los ciclos semafóricos basados en el flujo vehicular medido en tiempo real.
- **App de Movilidad Ciudadana:** Creación de una herramienta enfocada en conductores, repartidores y usuarios de transporte público para optimizar rutas y emitir alertas tempranas sobre incidentes viales.

---
*Desarrollado en colaboración con Amaya Brenda Tamara; Amaya, Paula; Hernandez Sofía Yasmín; Manrique, Agustin; Martinez, Cristian.
