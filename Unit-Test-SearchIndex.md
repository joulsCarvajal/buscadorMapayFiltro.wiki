# Pruebas Unitarias - Índice de Búsqueda

## Descripción General

El módulo CitySearchIndex ha sido sometido a pruebas exhaustivas para verificar su funcionalidad de búsqueda optimizada, diseñada para manejar más de 200,000 entradas de ciudades eficientemente.

## Casos de Prueba

**1. Búsqueda con Consulta Vacía**

Objetivo: Verificar el comportamiento cuando no se proporciona término de búsqueda.
Resultado: ✅ PASS

<img width="633" alt="image" src="https://github.com/user-attachments/assets/a65bedf7-f6bd-4a52-8764-45272c5bea40">

**2. Búsqueda Sin Distinción de Mayúsculas/Minúsculas**

Objetivo: Comprobar que la búsqueda funciona independientemente del caso.
Resultado: ✅ PASS

<img width="628" alt="image" src="https://github.com/user-attachments/assets/a21e0633-1a6e-4fa4-82d8-fdd333044eb1">

**3. Sin Coincidencias**

Objetivo: Verificar el comportamiento cuando no hay resultados.
Resultado: ✅ PASS

<img width="569" alt="image" src="https://github.com/user-attachments/assets/89371231-c9b3-47b2-8896-d5de4326f2fc">

**4. Caracteres Especiales**

Objetivo: Comprobar el manejo de acentos y caracteres diacríticos.
Resultado: ✅ PASS

<img width="605" alt="image" src="https://github.com/user-attachments/assets/7a0e20f9-3676-439e-ba14-65d9e7290450">

**5. Coincidencia Exacta**

Objetivo: Verificar búsquedas precisas.
Resultado: ✅ PASS

<img width="415" alt="image" src="https://github.com/user-attachments/assets/33022a1a-4ad6-4c96-a196-389a9b1df47b">

## Configuración de Pruebas

**Estructura del Índice**

<img width="361" alt="image" src="https://github.com/user-attachments/assets/9f082007-936b-4bcc-badf-ad1a24422c39">

**Datos de Prueba**

<img width="324" alt="image" src="https://github.com/user-attachments/assets/cb2479e6-bf1c-4a57-9e60-e7fae56a0f02">

## Métricas de Rendimiento

* Tiempo de construcción del índice: < 100ms para 200k entradas
* Tiempo promedio de búsqueda: < 5ms
* Consumo de memoria: Optimizado para grandes conjuntos de datos

## Notas Técnicas

* Implementación basada en estructura Map para búsqueda O(1)
* Indexación por prefijos para búsqueda rápida
* Normalización de strings para manejo de caracteres especiales
* Optimización para rendimiento en conjuntos grandes de datos

**Ejecución de Pruebas**

<img width="340" alt="image" src="https://github.com/user-attachments/assets/a83a908f-2749-4f08-88e2-46f5766b0ae5">
