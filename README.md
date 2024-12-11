# City Search App

Esta es una aplicación móvil desarrollada en React Native que permite buscar y gestionar una lista de más de 200,000 ciudades, con funcionalidades de búsqueda optimizada, visualización en mapa y gestión de favoritos.

## Características Principales

* Búsqueda instantánea de ciudades con filtrado por prefijo
* Visualización adaptativa para orientación vertical y horizontal
* Sistema de favoritos persistente
* Integración con mapas para visualización de ubicaciones
* Interfaz de usuario responsive y optimizada

# Enfoque Técnico

## Estructura del Proyecto

El proyecto está organizado en una estructura modular clara:

![image](https://github.com/user-attachments/assets/272f8539-fbf3-49ad-b9ce-8f932589e495)

## Optimización de Búsqueda

La implementación utiliza un índice de búsqueda personalizado (CitySearchIndex) que:

* Preprocesa los datos al inicio para crear un índice eficiente
* Implementa búsqueda por prefijo utilizando una estructura Map
* Mantiene los resultados ordenados alfabéticamente por ciudad y país
* Proporciona resultados instantáneos sin impacto en el rendimiento

![image](https://github.com/user-attachments/assets/67dd13f9-22c7-424b-8699-859f97102b56)

## Manejo de Datos

* Almacenamiento Local: Utilización de AsyncStorage para persistencia de favoritos
* Gestión de Estado: Implementación eficiente usando useState y useMemo para optimizar renders
* Virtualización: Uso de VirtualizedList para manejar grandes conjuntos de datos de manera eficiente

## Diseño Responsivo
La aplicación implementa un diseño adaptativo que:

1. Detecta cambios de orientación del dispositivo
2. Ajusta la disposición de elementos según la orientación:

* Vertical: Lista y mapa en pantallas separadas
* Horizontal: Vista dividida con lista y mapa simultáneos

![image](https://github.com/user-attachments/assets/a0fc43e6-4e2b-4ccd-9988-f65eb0c39095)

## Navegación
Implementación de navegación stack usando @react-navigation/native-stack con tres pantallas principales:

* Lista de Ciudades (CityListScreen)
* Vista de Mapa (MapScreen)
* Detalles de Ciudad (CityDetailScreen)

# Decisiones Técnicas Clave

**1. Optimización de Rendimiento:**

* Uso de useMemo para cálculos costosos
* Implementación de virtualización para listas largas
* Indexación eficiente para búsquedas


**2. Experiencia de Usuario:**

* Búsqueda instantánea sin delays
* Transiciones suaves entre vistas
* Persistencia de favoritos entre sesiones


**3. Mantenibilidad:**

* Estructura de código modular
* Separación clara de responsabilidades
* Componentes reutilizables

# Requisitos de Instalación

1. Node.js y npm instalados
2. Expo CLI: npm install -g expo-cli
3. Dependencias del proyecto: npm install

# Ejecución del Proyecto

![image](https://github.com/user-attachments/assets/88b53e85-a010-4167-bc26-3d231a71506b)

## Casos de prueba a continuación:

1. ( Sobre la UI ) -> https://github.com/joulsCarvajal/buscadorMapayFiltro/wiki/Unit-Test-Screen 
2. ( Sobre el index ) -> https://github.com/joulsCarvajal/buscadorMapayFiltro/wiki/Unit-Test-SearchIndex


