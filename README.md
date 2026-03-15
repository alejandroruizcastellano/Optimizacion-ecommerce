# Optimización eCommerce mediante CRO (Conversion Rate Optimization)

## 🗂️ Contexto del proyecto

Este proyecto analiza los datos transaccionales de un ecommerce del sector cosmético con evolución plana en los últimos meses. Se trabaja con 5 meses de histórico almacenados en una base de datos SQLite, conteniendo información de eventos del customer journey (visualizaciones, añadidos a carrito, eliminaciones y compras) de miles de sesiones de usuario. El volumen de datos integra múltiples tablas mensuales que registran cada interacción usuario-producto-sesión.

## 🎯 Objetivo del análisis

**¿Qué acciones concretas de optimización de conversión pueden incrementar el volumen de visitas cualificadas, la tasa de conversión y el ticket medio para revertir la tendencia plana de facturación?**

El proyecto busca extraer insights accionables desde los datos para diseñar un plan CRO basado en evidencia, identificando patrones temporales, comportamientos de compra y oportunidades de mejora en las tres palancas de crecimiento: más clientes, mayor frecuencia y ticket medio superior.

## 🛠️ Principales habilidades técnicas trabajadas

### Gestión y preparación de datos
- Integración de múltiples tablas desde base de datos SQLite con **SQLAlchemy**
- Limpieza, transformación y creación de datamart analítico con **pandas** y **numpy**
- Optimización de parsing de fechas para datasets grandes (> 1M registros)
- Feature engineering: extracción de variables temporales (hora, día, semana, mes)

### Análisis exploratorio y visualización
- Análisis de funnel de conversión y cálculo de KPIs por etapa del customer journey
- Visualizaciones estáticas con **matplotlib** y **seaborn** (histogramas, heatmaps, series temporales)
- Gráficos interactivos con **Plotly** (funnel charts, scatter plots)
- Análisis de tendencias, estacionalidad y patrones horarios/semanales

### Técnicas analíticas avanzadas
- **Análisis de cohortes**: medición de retención de clientes nuevos mes a mes
- **Análisis RFM** (Recency, Frequency, Monetary): segmentación de clientes de alto valor
- **Sistema de recomendación**: filtrado colaborativo basado en ítems utilizando distancia euclidiana (**scipy.spatial**)
- Cálculo de LTV (Lifetime Value) por cohorte de adquisición
- Análisis de elasticidad precio-demanda y optimización de catálogo

### Comunicación de resultados
- Generación de informe ejecutivo en **HTML** con diseño responsivo y CSS personalizado
- Documentación estructurada de insights con recomendaciones accionables
- Definición de baseline de métricas para medir impacto futuro de iniciativas CRO

## 📌 Conclusiones finales

1. **Ventanas temporales óptimas identificadas**: La concentración de inversión publicitaria en franjas horarias 9-13h y 18-20h, especialmente el domingo previo al Black Friday, puede maximizar el ROI. El análisis reveló que el 100% de las compras navideñas se adelanta a la semana del Black Friday, sin picos posteriores en Navidad, Reyes o San Valentín.

2. **Tasa de retención crítica del 10%**: Solo 1 de cada 10 clientes nuevos realiza una segunda compra. Este es el hallazgo con mayor potencial de impacto: implementar el sistema de recomendación desarrollado en campañas de email marketing y crear programas de fidelización basados en segmentación RFM podría duplicar la recurrencia.

3. **Optimización de catálogo necesaria**: El 50% de los productos no registran ventas y existen productos con alto volumen de visualizaciones pero baja conversión. La depuración del catálogo y el ajuste de precios en productos sensibles (< 5€) liberaría recursos para potenciar SKUs rentables.

4. **LTV de 42€ como techo de CPA**: El Lifetime Value mediano calculado a 4 meses establece el límite máximo de inversión en captación. Las 12 iniciativas CRO propuestas (organizadas en 5 palancas) están diseñadas para incrementar este LTV y generar ventaja competitiva mediante mayor capacidad de puja.

5. **Próximos pasos recomendados**: Implementación del recomendador en tiempo real en la tienda online, puesta en marcha de tests A/B sobre las hipótesis de mejora del funnel (actualmente en 60% carrito y 22% compra), y configuración de dashboards automatizados para monitorizar KPIs post-implementación de acciones CRO.

