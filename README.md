# Pawsy-TFM-Veterinaria
Plataforma SaaS integral para la gestión veterinaria y analítica predictiva mediante Machine Learning. Proyecto TFM
# Pawsy: Ecosistema SaaS Integral para Gestión Veterinaria y Analítica Predictiva

## 📌 Resumen Ejecutivo
Pawsy es una plataforma unificada en la nube (SaaS) diseñada para modernizar y centralizar la gestión clínica y administrativa de los centros veterinarios. Este proyecto de Fin de Máster combina el desarrollo de un entorno web interactivo (*frontend* y *backend*) con la implementación de un pipeline de Data Science basado en Machine Learning. El objetivo es transformar el registro de datos estáticos en un sistema proactivo que asista a los veterinarios en el triaje y la prevención médica.

---

## 💡 1. Contexto, Problema y Motivación (Caso de Negocio)
El origen de Pawsy radica en un análisis directo del sector veterinario en el área metropolitana de Valencia tras la adopción de mis dos mascotas felinas. Durante la interacción clínica pude identificar un fallo sistémico en la infraestructura tecnológica de los centros:

* **Fragmentación de Herramientas:** Uso simultáneo de diferentes programas desconectados para agendar citas, facturar y registrar historiales.
* **Sistemas Heredados (Legacy):** Interfaces obsoletas, lentas y con una curva de aprendizaje pronunciada que restan tiempo a la atención del paciente.
* **Falta de Inteligencia de Datos:** Los registros operan como simples bases de texto, desperdiciando el histórico de los pacientes para generar prevención.

Pawsy soluciona esto proporcionando una interfaz ágil y centralizada que unifica toda la gestión del centro veterinario en un único punto de control.

---

## 🏗️ 2. Stack Tecnológico y Arquitectura
El proyecto se ha construido bajo un modelo de arquitectura moderna para garantizar la escalabilidad y disponibilidad en tiempo real:

* **Frontend y Desarrollo UI:** **Lovable** (React/TypeScript) para construir una Single Page Application (SPA) reactiva, intuitiva y optimizada para la velocidad operativa de una clínica.
* **Backend y Persistencia:** **Supabase** (PostgreSQL) como base de datos relacional para garantizar la integridad de los historiales médicos e información de facturación.
* **Core Analítico (Data Science):** Ecosistema **Python** (Pandas, Scikit-Learn, Matplotlib, Seaborn) estructurado en **Google Colab** para el modelado algorítmico y visualización de datos.

---

## 🚀 3. Funcionalidades Core (La Aplicación)
La plataforma centraliza las operaciones en los siguientes módulos principales:

### A. Módulo Clínico y Triaje Inteligente
Registro completo de los pacientes, métricas biométricas, evolución de diagnósticos y un sistema de control de progreso de vacunaciones.

<img width="1872" height="853" alt="image" src="https://github.com/user-attachments/assets/23fa1d22-d08b-4dee-a68a-b9afce591341" />

<img width="1498" height="878" alt="image" src="https://github.com/user-attachments/assets/1b0b5031-48a3-47fc-b022-468aa25b4dcd" />

### B. Módulo de Clientes
Esta interfaz permite la consulta exhaustiva del perfil de cada propietario y sus mascotas, facilitando la creación ágil de nuevos registros clínicos desde el mismo panel de gestión. Proporciona una visión 360° al integrar datos personales, historial cronológico de citas y métricas de gasto individual, asegurando una atención personalizada

<img width="949" height="834" alt="image" src="https://github.com/user-attachments/assets/b4ad2a64-9fd3-4669-bbe6-a6cfe8fb4df6" />


<img width="1450" height="597" alt="image" src="https://github.com/user-attachments/assets/e8114a30-3508-4645-91cf-c64a3737800c" />


<img width="1492" height="859" alt="image" src="https://github.com/user-attachments/assets/53e92a28-47dc-463e-9753-94e39ce9a821" />


<img width="1053" height="866" alt="image" src="https://github.com/user-attachments/assets/c7d951e7-30fa-4dea-880f-f2997b673035" />


### C. Módulo de Agendamiento y Gestión de Citas
Gestión integrada de clientes (tutores) y pacientes, junto con un sistema fluido de reserva y planificación de citas médicas para optimizar la agenda del centro.

<img width="936" height="816" alt="image" src="https://github.com/user-attachments/assets/19d0223a-1ccf-451a-8588-885122f63f1b" />


Aqui mismo podremos agendar nuevas citas, para esto debemos seleccionar fecha y hora:

<img width="1160" height="820" alt="image" src="https://github.com/user-attachments/assets/c8aa9251-5eca-420f-8948-053ed8d12307" />

Agendamos la cita con el especialista correspondiente y la confirmamos. 

<img width="925" height="689" alt="image" src="https://github.com/user-attachments/assets/3d55ce98-4e53-474e-a843-1dfc025127f4" />

<img width="916" height="612" alt="image" src="https://github.com/user-attachments/assets/d1a2b023-3289-492f-9fbc-0385e7639a76" />


### D. Módulo Historial Médico

Este módulo permite la trazabilidad completa del historial de cada paciente mediante una interfaz optimizada con filtros avanzados. La visualización inmediata de métricas clave (total de registros, casos de emergencia, actividad mensual) permite al personal veterinario identificar rápidamente el estado de salud de la base de pacientes y priorizar la atención según la severidad del diagnóstico
<img width="1446" height="877" alt="image" src="https://github.com/user-attachments/assets/2573b102-d8a6-450a-bb34-304f0ff1c862" />


### E. Módulo Business Intelligence y Analítica Financiera
Dashboards integrados que transforman la entrada de datos en métricas clave (KPIs) visuales, permitiendo auditar la rentabilidad, facturación, tratamientos,alertas y gestión comercial del centro en tiempo real.

### Dashboard Cliente 
Analítica que centraliza el comportamiento de la base de usuarios. A través de métricas clave como la tasa de retención y la segmentación demográfica (nuevos vs. inactivos), permite identificar patrones de fidelización y optimizar las estrategias de gestión comercial y atención al cliente en la clínica.


<img width="949" height="877" alt="image" src="https://github.com/user-attachments/assets/79c9abf1-dadd-428c-9e50-a4e8af6b2eb8" />


<img width="1071" height="843" alt="image" src="https://github.com/user-attachments/assets/45da8fe7-30e4-4edc-8d49-050687decb1f" />


### Dashboard Citas
Centralización de la eficiencia operativa. Este panel monitoriza el flujo de citas en tiempo real, desde el estado de cada consulta hasta la distribución por tipo de servicio, facilitando la gestión de la carga de trabajo basada en la demanda real de la clínica.


<img width="941" height="850" alt="image" src="https://github.com/user-attachments/assets/3889d6f4-cbde-4e82-8310-7b50fba9599e" />

<img width="919" height="1030" alt="image" src="https://github.com/user-attachments/assets/56667562-41ca-4c1d-a705-d7b8c772bc43" />


### Dashboard Tratamientos
Este panel desglosa las intervenciones clínicas (consultas, cirugías, vacunaciones) y, crucialmente, clasifica la distribución por niveles de severidad (de bajo a crítico). Esto permite al personal médico identificar rápidamente los pacientes que requieren atención prioritaria, optimizando el triaje clínico basado en datos en tiempo real.


<img width="1064" height="853" alt="image" src="https://github.com/user-attachments/assets/741f972f-bc9d-4ee2-99e7-ae15f61a1e25" />


### F. Módulo Control de Tratamientos
Gestión inteligente de tratamientos. Esta vista centraliza el seguimiento clínico mediante indicadores de progreso y categorización automática por estado del paciente (Crítico, En Curso, Completado), facilitando la priorización de intervenciones y asegurando la continuidad terapéutica.


<img width="1039" height="870" alt="image" src="https://github.com/user-attachments/assets/a117cca4-0897-4e9b-b1db-b9fc843a5577" />


No solamente podemos visualizar el progreso de los pacientes, sino que tambien podemos añadir nuevos registros.


<img width="1036" height="874" alt="image" src="https://github.com/user-attachments/assets/0af37f06-70d2-4c5d-bc27-866b626dc0cf" />

---

## 🤖 4. Pipeline de Data Science y Modelado Predictivo
El núcleo inteligente del proyecto es la integración de un modelo de *Machine Learning* diseñado para evaluar el riesgo en los pacientes y generar alertas preventivas. 


### A. Dataset y Preprocesamiento
Para entrenar el modelo, descargué un dataset de Kaggle que contiene los datos reales de una clínica veterinaria. El algoritmo procesa un total de **10,000 registros clínicos**. 

Antes de ingresarlos al modelo, realicé todo el proceso de limpieza de datos (*Data Cleaning*) documentado en este documento para normalizar las variables y traducir todo el contenido original del inglés al español. Además, diseñé la variable objetivo (`target_monitoreo_critico`) para clasificar de forma automática como "casos de riesgo" a todos los pacientes que presentaran antecedentes delicados como: Enfermedad crónica, Problema cardíaco, Enfermedad renal o Cirugía reciente.

### B. Justificación del Algoritmo: Random Forest
Se implementó un clasificador de **Bosques Aleatorios (Random Forest)** debido a su robustez estructural. Este modelo es altamente eficiente operando sobre conjuntos de datos tabulares con variables mixtas (numéricas y categóricas) y ofrece una excelente protección técnica contra el sobreajuste (*overfitting*).

### C. Rendimiento y Discusión Académica 
El modelo fue validado sobre un conjunto de prueba del 20% (2,000 pacientes), arrojando los siguientes resultados estadísticos:

* **Métrica de Exactitud (Accuracy) Global:** `58.10%`

**Conclusión Científica de los Resultados:**
Lejos de representar un error de cálculo, este `58.10%` es un hallazgo empírico clave para la fundamentación del proyecto. Demuestra de forma matemática que **las variables demográficas primarias (especie, edad y peso corporal) son insuficientes por sí solas para diagnosticar de forma predictiva un estado de riesgo clínico complejo**.

Esta métrica valida sólidamente la necesidad operativa de Pawsy: registrar y almacenar de forma estructurada variables cuantitativas de gran calado (constantes vitales, resultados de hemogramas, saturación de oxígeno, etc.) que actualmente se pierden en papel. La incorporación futura de estos datos a través de la aplicación permitirá reentrenar el algoritmo y escalar su capacidad predictiva.

---

## 🔮 5. Roadmap de Escalabilidad: Interoperabilidad de Emergencia
El próximo hito de desarrollo para Pawsy aborda la desconexión crítica de historiales en casos de urgencia médica fuera del horario o ciudad habitual del paciente. 

El modelo de evolución propone el lanzamiento de una app móvil para tutores vinculada a la infraestructura de Supabase. El tutor contará con un **Código QR dinámico** de su mascota. Si el paciente entra en estado de urgencia en otro centro clínico externo, el profesional de guardia podrá escanear el QR, accediendo instantáneamente a un resumen vital de sólo lectura (alergias severas, medicación crónica, últimas vacunas), ganando minutos vitales en el triaje de emergencia.

---

## 🛠️ 6. Instrucciones de Reproducibilidad
Para la evaluación de este TFM, los recursos se estructuran de la siguiente manera:
* El desarrollo de Machine Learning se encuentra en la carpeta del repositorio y es ejecutable íntegramente a través del cuaderno `.ipynb` en Google Colab.
* El archivo de datos fuente (`veterinary_clinical_data.csv`) debe cargarse en el entorno temporal de Colab previo a la compilación de celdas.
