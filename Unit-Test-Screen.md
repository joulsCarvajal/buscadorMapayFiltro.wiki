# Pruebas Unitarias - CityDetailScreen

## Descripción General

El componente CityDetailScreen ha sido sometido a una serie de pruebas unitarias para verificar su correcta funcionalidad. Las pruebas cubren aspectos clave como la renderización de información, manejo de favoritos, adaptación a diferentes orientaciones de pantalla y gestión del estado.

## Casos de Prueba

**1. Renderización de Información de Ciudad**

**Objetivo:** Verificar que la información básica de la ciudad se muestra correctamente.
Resultado: ✅ PASS (184 ms)

<img width="514" alt="image" src="https://github.com/user-attachments/assets/75c21b44-9aa7-4041-8099-ba77bce1adcb">

**2. Manejo de Favoritos**

Objetivo: Comprobar la funcionalidad de marcar/desmarcar ciudades como favoritas.
Resultado: ✅ PASS (42 ms)

<img width="476" alt="image" src="https://github.com/user-attachments/assets/c245cfeb-6b0a-4e8d-b8cf-be755d265486">

**3. Adaptación a Orientación**

Objetivo: Verificar que la interfaz se adapta correctamente a cambios de orientación.
Resultado: ✅ PASS (10 ms)

<img width="480" alt="image" src="https://github.com/user-attachments/assets/3440bbe3-92b7-4ee1-9c8c-ccf1ab403d27">

**4. Estado de Favoritos al Montar**

Objetivo: Verificar la carga inicial del estado de favoritos.
Resultado: ✅ PASS (54 ms)

<img width="503" alt="image" src="https://github.com/user-attachments/assets/910ad19e-13ee-4357-9505-c719dca1fe30">

## Configuración de Pruebas

**Mocks Implementados**

* @expo/vector-icons/MaterialIcons
* expo-font
* react-native-maps
* @react-native-async-storage/async-storage
* Funciones de almacenamiento (getFavorites, toggleFavorite)

**Datos de Prueba**

<img width="207" alt="image" src="https://github.com/user-attachments/assets/750586df-1994-40e3-931b-ba0734f7039c">

## Métricas de Rendimiento

* Tiempo total de ejecución: 0.971 segundos
* Total de pruebas: 4
* Pruebas exitosas: 4
* Fallos: 0
* Snapshots: 0

<img width="623" alt="image" src="https://github.com/user-attachments/assets/8322c625-8141-4c21-a7ba-334658180da1">

## Notas técnicas

* Se utilizó @testing-library/react-native para las pruebas
* Las pruebas son asíncronas y utilizan waitFor para manejar operaciones asíncronas
* Se implementó un sistema de mocks para simular las dependencias externas
* La orientación de la pantalla se simula mediante el mock de useWindowDimensions
