# MINI PROYECTO 3 – ANÁLISIS Y PRONÓSTICO DE SERIES DE TIEMPO

## Descripción
Este proyecto corresponde al **Mini Proyecto 3** de la asignatura **Estadística y Probabilidad II**, desarrollado en la **Universidad Autónoma de Occidente** durante el periodo académico **2025-3**.

El trabajo se enfoca en el **análisis, modelación y pronóstico de series de tiempo**, aplicando metodologías estadísticas formales para la identificación, validación y selección de modelos adecuados según las características de cada serie.

---

## Casos de Estudio

### Caso 1: Serie de Tiempo Semanal
Se analiza una serie semanal con comportamiento altamente irregular y sin tendencia ni estacionalidad clara.

**Metodología aplicada:**
- Análisis Exploratorio de Datos (EDA)
- Medias móviles
- Suavización Exponencial Simple (SES)
- Modelos de Holt y Holt-Winters
- Comparación mediante métricas MSE, RMSE y MAPE

**Conclusión:**
Los modelos más adecuados fueron **Media Móvil (k=4)** y **SES**, mientras que Holt y Holt-Winters no resultaron apropiados debido a la ausencia de tendencia y estacionalidad.

---

### Caso 2: Viviendas de Propiedad Privada
Se estudia una serie mensual con **fuerte estacionalidad anual** y comportamiento no estacionario.

**Metodología aplicada:**
- Imputación de valores faltantes mediante interpolación
- Descomposición de la serie
- Pruebas de estacionariedad (ADF y Ljung-Box)
- Diferenciación regular y estacional
- Modelación AR, MA, ARMA y ARIMA
- Selección de modelo mediante AIC y BIC

**Conclusión:**
El modelo **MA(1)** fue seleccionado como el más adecuado y se realizó un **pronóstico de 6 periodos**.

---

### Caso 3: Consumo Personal
Se analiza una serie económica de cambios porcentuales en el consumo personal con volatilidad, tendencia y componentes autorregresivos.

**Metodología aplicada:**
- EDA y descomposición
- Pruebas de estacionariedad
- Modelos AR, MA y ARMA
- Evaluación de desempeño predictivo

**Conclusión:**
El modelo **ARMA(1,1)** presentó el mejor desempeño predictivo y fue utilizado para generar pronósticos.

---

## Herramientas y Técnicas
- Análisis Exploratorio de Datos (EDA)
- Pruebas de estacionariedad (ADF, Ljung-Box)
- Medias móviles y suavización exponencial
- Modelos AR, MA, ARMA y ARIMA
- Criterios AIC y BIC
- Pronóstico de series de tiempo

---

## Autor
**Bryan Burbano Carvajal**  
Estadística y Probabilidad II  
Universidad Autónoma de Occidente  
Periodo 2025-3


## Contratación
Si quieres contratarme puedes escribirme a bryanburbanocarvajal24@gmail.com para consultas.
