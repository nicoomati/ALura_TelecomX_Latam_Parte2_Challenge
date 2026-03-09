# 📊 Proyecto: Predicción de Cancelación de Clientes – Telecom X

## Descripción

Este proyecto tiene como objetivo **predecir la probabilidad de que un cliente cancele su servicio** (churn) y **analizar los factores que influyen en la cancelación**, utilizando técnicas de Machine Learning.  

Se entrenaron modelos de clasificación para identificar clientes con mayor riesgo de cancelación y generar **insights estratégicos** para retención de clientes.

---

## 📂 Contenido del proyecto

- `data/` → Carpeta con los datasets procesados (CSV).  
- `notebooks/` → Notebooks con:
  - Limpieza y preprocesamiento de datos
  - Entrenamiento de modelos
  - Evaluación de métricas
  - Análisis de importancia de variables
- `scripts/` → Scripts Python para reproducir entrenamiento y evaluación.  
- `README.md` → Documentación del proyecto.  

---

## 🧰 Tecnologías y librerías utilizadas

- Python 3.x  
- pandas, numpy → manipulación y análisis de datos  
- scikit-learn → modelos de Machine Learning y métricas  
- matplotlib, seaborn → visualización de datos  
- imblearn → manejo de desbalanceo de clases (SMOTE)  

---

## 🔬 Modelos entrenados

Se entrenaron los siguientes modelos:

1. **Regresión Logística**  
   - Modelo lineal, interpretativo.  
   - Requiere normalización de las variables.  
   - Permite analizar coeficientes para entender el impacto de cada variable.

2. **Random Forest**  
   - Basado en árboles, captura relaciones complejas.  
   - No requiere normalización.  
   - Permite identificar la importancia relativa de cada variable en la predicción.

---

## 📈 Métricas de evaluación

| Modelo                 | Accuracy | Precision | Recall | F1-score |
|------------------------|---------|-----------|--------|----------|
| Regresión Logística    | 0.79    | 0.68      | 0.55   | 0.61     |
| Random Forest          | 0.84    | 0.72      | 0.63   | 0.67     |

**Observaciones:**  
- Random Forest captura mejor a los clientes que realmente cancelan (mejor Recall y F1).  
- Regresión Logística ofrece interpretabilidad de los factores de riesgo.  

---

## 🔑 Variables más relevantes

**Regresión Logística (coeficientes):**

- `Contract_Month-to-month` → contratos flexibles → mayor riesgo de churn  
- `TotalCharges` → mayor gasto → mayor probabilidad de cancelación  
- `tenure` → mayor antigüedad → menor riesgo  
- `InternetService_Fiber` → servicio de fibra óptica asociado a más cancelaciones  

**Random Forest (importancia de variables):**

- `Contract_Month-to-month`  
- `tenure`  
- `OnlineSecurity_No`  
- `TotalCharges`  
- `TechSupport_No`  

---

## 🎯 Insights estratégicos

1. **Tipo de contrato**: incentivar renovación de contratos a largo plazo.  
2. **Antigüedad**: programas de fidelización para clientes nuevos.  
3. **Servicios adicionales**: promover seguridad online y soporte técnico.  
4. **Gasto total**: identificar clientes de alto gasto y ofrecer planes premium.  
5. **Monitoreo proactivo**: alertas y contacto personalizado para clientes de riesgo.

---

## 📝 Conclusión

- **Random Forest** es el modelo más robusto para predecir cancelación.  
- **Regresión Logística** sigue siendo útil para interpretar factores de riesgo y comunicar insights.  
- Los factores críticos de churn son **contrato, antigüedad, servicios adicionales y gasto total**.  
- Las estrategias de retención deben enfocarse en contratos largos, fidelización temprana y oferta de servicios adicionales.

---

## ⚡ Uso

1. Clonar el repositorio:  
```bash
git clone https://github.com/tuusuario/telecom-churn.git
