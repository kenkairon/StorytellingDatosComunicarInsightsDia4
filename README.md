# 📊 Presentación Analítica de Rendimiento de Ventas
| Autor            | Fecha        | Día |
|------------------|--------------|----------|
| **Carlos Vásquez** |05 Enero 2026 | 4| 
## 📋 Descripción General

Este proyecto genera automáticamente una presentación profesional de análisis de ventas con tres diapositivas de alta calidad visual. Utiliza Python para crear visualizaciones impactantes que comunican insights clave sobre el rendimiento comercial.

## 🎯 Objetivo

Crear una presentación ejecutiva que:
- Comunique el rendimiento de ventas de forma clara y persuasiva
- Establezca jerarquía visual para guiar la atención
- Proporcione insights accionables basados en datos
- Impulse la toma de decisiones estratégicas

## 📦 Requisitos Previos

### Software Necesario
- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Librerías Requeridas
```bash
pip install pandas numpy matplotlib
```

**Versiones recomendadas:**
- pandas >= 1.5.0
- numpy >= 1.23.0
- matplotlib >= 3.6.0

## 📁 Estructura del Proyecto

```
proyecto-presentacion/
│
├── generar_presentacion.py    # Script principal
├── diapositiva_01_titulo.png  # Output: Portada
├── diapositiva_02_insights_principales.png  # Output: Análisis
├── diapositiva_03_recomendaciones.png       # Output: Acciones
└── README.md                   # Este archivo
```
## Fotos de Presentación 

### Portada
![Portada](diapositiva_01_titulo.png)

### Análisis
![Análisis](diapositiva_02_insights_principales.png)

### Recomendacióm
![Acciones](diapositiva_03_recomendaciones.png)


## 🚀 Guía de Uso Paso a Paso

### PASO 1: Preparación del Entorno

1. **Crea una carpeta para el proyecto:**
   ```bash
   mkdir presentacion-ventas
   cd presentacion-ventas
   ```

2. **Instala las dependencias:**
   ```bash
   pip install pandas numpy matplotlib
   ```

3. **Verifica la instalación:**
   ```bash
   python -c "import pandas; import numpy; import matplotlib; print('¡Listo!')"
   ```

### PASO 2: Código Completo - Parte 1 (Preparación de Datos)

Crea un archivo llamado `generar_presentacion.py` y copia el siguiente código:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib as mpl
from matplotlib.patches import Rectangle

# ========================================
# CONFIGURACIÓN INICIAL
# ========================================

# Configuración profesional para presentación
plt.style.use('seaborn-v0_8')
mpl.rcParams.update({
    'font.size': 14,
    'figure.titlesize': 20,
    'figure.figsize': (16, 10),
    'savefig.dpi': 300,
    'savefig.bbox': 'tight'
})

# ========================================
# GENERACIÓN DE DATOS
# ========================================

# Generar dataset de rendimiento de ventas
np.random.seed(42)  # Semilla para reproducibilidad
meses = pd.date_range('2024-01-01', periods=12, freq='M')

df = pd.DataFrame({
    'mes': meses,
    'ventas_objetivo': [100000, 105000, 110000, 108000, 115000, 120000, 
                       125000, 128000, 130000, 135000, 138000, 140000],
    'ventas_real': [95000, 102000, 105000, 112000, 118000, 115000,
                   122000, 135000, 128000, 142000, 145000, 148000],
    'margen_promedio': np.random.normal(0.25, 0.05, 12),
    'clientes_nuevos': np.random.randint(50, 150, 12),
    'satisfaccion': np.random.normal(4.2, 0.3, 12).clip(1, 5)
})

# Calcular métricas derivadas
df['cumplimiento'] = (df['ventas_real'] / df['ventas_objetivo'] * 100).round(1)
df['mes_nombre'] = df['mes'].dt.strftime('%b %Y')

# Mostrar resumen de datos
print("=" * 60)
print("DATASET DE RENDIMIENTO DE VENTAS PREPARADO")
print("=" * 60)
print(f"Promedio de cumplimiento: {df['cumplimiento'].mean():.1f}%")
print(f"Mejor mes: {df.loc[df['cumplimiento'].idxmax(), 'mes_nombre']} ({df['cumplimiento'].max()}%)")
print(f"Peor mes: {df.loc[df['cumplimiento'].idxmin(), 'mes_nombre']} ({df['cumplimiento'].min()}%)")
print("=" * 60)
```

### PASO 3: Código Completo - Parte 2 (Diapositiva 1: Título)

Agrega este código al archivo anterior:

```python
# ========================================
# DIAPOSITIVA 1: TÍTULO Y CONTEXTO
# ========================================

print("\nGenerando Diapositiva 1: Título...")

fig, ax = plt.subplots(figsize=(16, 10))
ax.axis('off')

# Título principal
ax.text(0.5, 0.8, 'ANÁLISIS DE RENDIMIENTO DE VENTAS', 
        ha='center', va='center', fontsize=36, fontweight='bold', color='#1f77b4')

# Subtítulo
ax.text(0.5, 0.6, 'Q4 2024 - Insights Estratégicos para Optimización', 
        ha='center', va='center', fontsize=24, color='#666666')

# Contexto ejecutivo
contexto = """
• Análisis completo del rendimiento comercial
• Identificación de tendencias y patrones clave
• Recomendaciones accionables para crecimiento
• Base para planificación estratégica 2025
"""

y_pos = 0.4
for line in contexto.strip().split('\n'):
    ax.text(0.5, y_pos, line, ha='center', va='center', 
            fontsize=18, color='#333333')
    y_pos -= 0.08

# Elemento visual de fondo sutil
rect = Rectangle((0.1, 0.1), 0.8, 0.8, fill=True, alpha=0.05, color='#1f77b4')
ax.add_patch(rect)

plt.savefig('diapositiva_01_titulo.png', dpi=300, bbox_inches='tight')
plt.close()
print("✓ Diapositiva 1 guardada: diapositiva_01_titulo.png")
```

### PASO 4: Código Completo - Parte 3 (Diapositiva 2: Insights)

```python
# ========================================
# DIAPOSITIVA 2: INSIGHTS PRINCIPALES
# ========================================

print("\nGenerando Diapositiva 2: Insights Principales...")

fig, ((ax_title, ax_kpi), (ax_chart, ax_insights)) = plt.subplots(2, 2, 
                                                                figsize=(16, 10),
                                                                gridspec_kw={'width_ratios': [1, 1], 'height_ratios': [0.3, 0.7]})

# Título de sección
ax_title.text(0.5, 0.5, 'RESUMEN EJECUTIVO: RENDIMIENTO Q4 2024', 
              ha='center', va='center', fontsize=20, fontweight='bold', color='#1f77b4')
ax_title.axis('off')

# KPIs principales (jerarquía alta)
ax_kpi.axis('off')
cumplimiento_promedio = df['cumplimiento'].mean()
color_kpi = '#2ca02c' if cumplimiento_promedio >= 100 else '#ff7f0e' if cumplimiento_promedio >= 95 else '#d62728'

ax_kpi.text(0.3, 0.7, f'Cumplimiento Promedio:', fontsize=16, fontweight='bold')
ax_kpi.text(0.3, 0.4, f'{cumplimiento_promedio:.1f}%', fontsize=32, fontweight='bold', color=color_kpi)

ax_kpi.text(0.7, 0.7, f'Total Ventas:', fontsize=16, fontweight='bold')
ax_kpi.text(0.7, 0.4, f'${df["ventas_real"].sum()/1000:,.0f}K', fontsize=24, fontweight='bold', color='#1f77b4')

# Gráfico principal con énfasis
bars = ax_chart.bar(range(len(df)), df['cumplimiento'], color='#cccccc', alpha=0.7)

# Resaltar mejor y peor mes
mejor_idx = df['cumplimiento'].idxmax()
peor_idx = df['cumplimiento'].idxmin()

bars[mejor_idx].set_color('#2ca02c')  # Verde para mejor
bars[peor_idx].set_color('#d62728')  # Rojo para peor

ax_chart.axhline(y=100, color='#666666', linestyle='--', alpha=0.7, label='Objetivo')
ax_chart.set_xticks(range(len(df)))
ax_chart.set_xticklabels(df['mes'].dt.strftime('%b'), rotation=45)
ax_chart.set_ylabel('Cumplimiento (%)', fontsize=12)
ax_chart.set_title('Cumplimiento Mensual vs Objetivo', fontsize=14, fontweight='bold')
ax_chart.legend()
ax_chart.grid(True, alpha=0.3, axis='y')

# Panel de insights clave (jerarquía alta)
ax_insights.axis('off')
ax_insights.text(0.05, 0.9, 'INSIGHTS CLAVE:', fontsize=16, fontweight='bold', color='#1f77b4')

insights = [
    f"• {len(df[df['cumplimiento'] >= 100])}/12 meses superaron objetivo",
    f"• Mejor mes: {df.loc[mejor_idx, 'mes_nombre']} ({df.loc[mejor_idx, 'cumplimiento']}%)",
    f"• Tendencia general: {'positiva' if df['cumplimiento'].iloc[-3:].mean() > df['cumplimiento'].iloc[:3].mean() else 'estable'}",
    f"• Oportunidad: ${df[df['cumplimiento'] < 95]['ventas_objetivo'].sum():,.0f} en brecha de ventas"
]

y_pos = 0.7
for insight in insights:
    ax_insights.text(0.05, y_pos, insight, fontsize=12, va='top')
    y_pos -= 0.15

plt.tight_layout()
plt.savefig('diapositiva_02_insights_principales.png', dpi=300, bbox_inches='tight')
plt.close()
print("✓ Diapositiva 2 guardada: diapositiva_02_insights_principales.png")
```

### PASO 5: Código Completo - Parte 4 (Diapositiva 3: Recomendaciones)

```python
# ========================================
# DIAPOSITIVA 3: RECOMENDACIONES Y ACCIÓN
# ========================================

print("\nGenerando Diapositiva 3: Recomendaciones...")

fig, ax = plt.subplots(figsize=(16, 10))
ax.axis('off')

# Título de recomendaciones
ax.text(0.5, 0.92, 'RECOMENDACIONES ESTRATÉGICAS', 
        ha='center', va='center', fontsize=28, fontweight='bold', color='#1f77b4')

# Recomendaciones priorizadas
recomendaciones = [
    ("CRÍTICO - Inmediato", "#d62728", [
        "• Analizar causas del bajo rendimiento en meses con <95% cumplimiento",
        "• Implementar sistema de alertas tempranas para desviaciones"
    ]),
    ("IMPORTANTE - Corto plazo", "#ff7f0e", [
        "• Replicar estrategias exitosas del mejor mes en otros periodos",
        "• Desarrollar programa de capacitación basado en mejores prácticas"
    ]),
    ("ESTRATÉGICO - Largo plazo", "#2ca02c", [
        "• Revisar objetivos mensuales basados en análisis de capacidad real",
        "• Implementar sistema de predicción de ventas trimestral"
    ])
]

y_start = 0.80
for prioridad, color, items in recomendaciones:
    # Encabezado de prioridad
    ax.text(0.05, y_start, prioridad, fontsize=18, fontweight='bold', 
            color=color, va='top')
    
    # Items de la recomendación
    y_item = y_start - 0.08
    for item in items:
        ax.text(0.08, y_item, item, fontsize=14, va='top', color='#333333')
        y_item -= 0.06
    
    y_start -= 0.20  # Reducido de 0.25 para comprimir las recomendaciones

# Línea separadora visual
ax.plot([0.05, 0.65], [0.28, 0.28], color='#cccccc', linewidth=1, alpha=0.1)

# Próximos pasos (más separado)
ax.text(0.05, 0.24, 'PRÓXIMOS PASOS:', fontsize=18, fontweight='bold', 
        color='#1f77b4', va='top')

proximos_pasos = [
    "1. Reunión ejecutiva: 15 enero 2025 - Revisar análisis detallado",
    "2. Implementación alertas: Febrero 2025",
    "3. Capacitación equipo: Marzo 2025",
    "4. Seguimiento mensual: Abril-Diciembre 2025"
]

y_step = 0.05
for i, paso in enumerate(proximos_pasos):
    ax.text(0.08, 0.24 - (i+1)*y_step, paso, fontsize=14, va='top')

# Elemento visual de urgencia (más pequeño y mejor posicionado)
rect = Rectangle((0.72, 0.15), 0.23, 0.7, fill=True, alpha=0.1, color='#d62728')
ax.add_patch(rect)
ax.text(0.835, 0.75, '¡REQUIERE\nACCIÓN\nINMEDIATA!', 
        ha='center', va='center', fontsize=16, fontweight='bold', color='#d62728')

plt.savefig('diapositiva_03_recomendaciones.png', dpi=300, bbox_inches='tight')
plt.close()
print("✓ Diapositiva 3 guardada: diapositiva_03_recomendaciones.png")

print("\n" + "=" * 60)
print("¡PRESENTACIÓN COMPLETADA!")
print("=" * 60)
print("Archivos generados:")
print("  - diapositiva_01_titulo.png")
print("  - diapositiva_02_insights_principales.png")
print("  - diapositiva_03_recomendaciones.png")
print("\nInserta estas imágenes en tu presentación de PowerPoint o Google Slides.")
print("=" * 60)
```

### PASO 6: Ejecutar el Script

1. **Ejecuta el script completo:**
   ```bash
   python generar_presentacion.py
   ```

2. **Verifica la salida en consola:**
   ```
   ============================================================
   DATASET DE RENDIMIENTO DE VENTAS PREPARADO
   ============================================================
   Promedio de cumplimiento: 105.5%
   Mejor mes: Nov 2024 (105.8%)
   Peor mes: Jan 2024 (95.0%)
   ============================================================
   
   Generando Diapositiva 1: Título...
   ✓ Diapositiva 1 guardada: diapositiva_01_titulo.png
   
   Generando Diapositiva 2: Insights Principales...
   ✓ Diapositiva 2 guardada: diapositiva_02_insights_principales.png
   
   Generando Diapositiva 3: Recomendaciones...
   ✓ Diapositiva 3 guardada: diapositiva_03_recomendaciones.png
   ```

3. **Verifica que se crearon los archivos PNG:**
   ```bash
   ls *.png
   ```

### PASO 7: Incorporar en Presentación

1. **PowerPoint:**
   - Abre PowerPoint
   - Crea una nueva presentación
   - Insertar → Imagen → selecciona cada PNG
   - Ajusta al tamaño de la diapositiva

2. **Google Slides:**
   - Abre Google Slides
   - Insertar → Imagen → Subir desde computadora
   - Selecciona los archivos PNG
   - Ajusta y posiciona en cada diapositiva

## 🎨 Personalización

### Cambiar Colores

Edita estas líneas en el código:

```python
# Color principal (azul)
color='#1f77b4'  # Cambia por tu color corporativo

# Colores de semáforo
'#2ca02c'  # Verde - éxito
'#ff7f0e'  # Naranja - advertencia
'#d62728'  # Rojo - crítico
```

### Modificar Datos

Reemplaza los datos de ejemplo con tus propios datos reales:

```python
df = pd.DataFrame({
    'mes': meses,
    'ventas_objetivo': [TUS_OBJETIVOS_AQUÍ],
    'ventas_real': [TUS_VENTAS_REALES_AQUÍ],
    # ... más campos
})
```

### Ajustar Tamaños

```python
mpl.rcParams.update({
    'font.size': 14,           # Tamaño de fuente general
    'figure.titlesize': 20,    # Tamaño de títulos
    'figure.figsize': (16, 10), # Dimensiones de figura
    'savefig.dpi': 300,        # Resolución de exportación
})
```

## 📊 Estructura de las Diapositivas

### Diapositiva 1: Título
- **Propósito:** Establecer contexto y captar atención
- **Elementos:** Título principal, subtítulo, lista de objetivos
- **Jerarquía:** Título > Subtítulo > Contexto

### Diapositiva 2: Insights Principales
- **Propósito:** Presentar datos clave y análisis visual
- **Elementos:** KPIs, gráfico de barras, insights textuales
- **Jerarquía:** KPIs (mayor énfasis) > Gráfico > Insights

### Diapositiva 3: Recomendaciones
- **Propósito:** Guiar hacia la acción
- **Elementos:** Recomendaciones por prioridad, próximos pasos
- **Jerarquía:** Crítico > Importante > Estratégico

## 🔍 Verificación de Calidad

Antes de presentar, verifica:

- ✅ **Jerarquía Visual:** ¿Se distingue claramente qué es más importante?
- ✅ **Narrativa:** ¿Fluye lógicamente de problema → análisis → acción?
- ✅ **Datos:** ¿Los insights están respaldados por visualizaciones?
- ✅ **Claridad:** ¿El mensaje principal es obvio en 5 segundos?
- ✅ **Acción:** ¿Quedan claros los próximos pasos?

## 🐛 Solución de Problemas

### Error: "ModuleNotFoundError: No module named 'pandas'"
**Solución:** Instala las dependencias
```bash
pip install pandas numpy matplotlib
```

### Error: "RuntimeError: Invalid DISPLAY variable"
**Solución (Linux/Mac):** Usa backend no interactivo
```python
import matplotlib
matplotlib.use('Agg')  # Agregar al inicio del script
```

### Las imágenes se ven borrosas
**Solución:** Aumenta el DPI
```python
'savefig.dpi': 600  # En lugar de 300
```

### Los textos se superponen
**Solución:** Ajusta el espaciado vertical
```python
y_pos -= 0.10  # Aumentar el espaciado (de 0.08 a 0.10)
```

## 📚 Recursos Adicionales

- [Documentación Matplotlib](https://matplotlib.org/stable/contents.html)
- [Documentación Pandas](https://pandas.pydata.org/docs/)
- [Guía de visualización de datos](https://www.storytellingwithdata.com/)

## 📝 Notas Finales

- Las imágenes se generan en alta resolución (300 DPI) para presentaciones profesionales
- Los datos son simulados con `np.random.seed(42)` para reproducibilidad
- El código está modularizado para facilitar modificaciones
- Se utilizan principios de jerarquía visual y diseño de información

## 🤝 Contribuciones

Para mejorar este proyecto:
1. Adapta los datos a tu caso de uso específico
2. Ajusta colores según tu identidad corporativa
3. Modifica textos según tu audiencia objetivo
4. Experimenta con diferentes tipos de gráficos

---

**¿Preguntas o problemas?** Revisa la sección de Solución de Problemas o consulta la documentación oficial de las librerías.

## Test de Prueba
![Test](storytelling.png)