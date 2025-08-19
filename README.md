📊 Análisis de Evasión de Clientes (Churn)

Este proyecto tiene como objetivo analizar la evasión de clientes (churn) en una empresa de telecomunicaciones, identificando patrones y factores que influyen en la decisión de cancelar el servicio.
El análisis incluye limpieza, transformación de datos, análisis exploratorio y generación de insights estratégicos para reducir la tasa de cancelación.

🔹 Contenido del Proyecto

Limpieza y Tratamiento de Datos

Normalización de columnas anidadas.

Manejo de valores nulos.

Eliminación de duplicados.

Conversión de variables binarias (Yes/No → 1/0).

Creación de variables derivadas como Cuentas_Diarias.

Análisis Exploratorio de Datos (EDA)

Distribución del churn entre clientes.

Churn por variables categóricas (género, contrato, método de pago, tipo de internet).

Churn por variables numéricas (total gastado, meses de contrato, facturación mensual).

Visualizaciones con matplotlib y seaborn.

Conclusiones e Insights

Contratos mensuales y métodos de pago electronic check tienen mayor churn.

Clientes con tenure bajo tienden a cancelar más rápido.

Facturas mensuales altas se asocian a mayor evasión.

Clientes que cancelan gastan menos en total, lo que sugiere fuga temprana.

Recomendaciones

Incentivar contratos de largo plazo con descuentos.

Promover métodos de pago más estables (tarjeta/débito).

Programas de fidelización temprana.

Segmentación de clientes con facturas altas.

Construcción de un modelo predictivo de churn.

🔹 Tecnologías Utilizadas

Python 🐍

Pandas

Matplotlib

Seaborn

Google Colab / Jupyter Notebook

🔹 Visualizaciones de Ejemplo

Distribución general del churn (barras y pie chart).

Boxplots de tenure, Charges.Total y Charges.Monthly según churn.

Histogramas comparativos de clientes que cancelaron vs los que permanecieron.

Tasa de churn por contrato, método de pago y servicio de internet.

🔹 Cómo Ejecutar

Clonar este repositorio:

git clone https://github.com/tu_usuario/nombre_repositorio.git


Abrir el notebook en Google Colab o Jupyter.

Instalar dependencias si es necesario:

pip install pandas matplotlib seaborn


Ejecutar todas las celdas del notebook para reproducir el análisis.

🔹 Resultados Esperados

El informe final incluye métricas descriptivas, visualizaciones y conclusiones que permiten a la empresa anticipar y reducir la evasión de clientes.
Los insights generados pueden ser utilizados como base para un modelo de predicción de churn.
