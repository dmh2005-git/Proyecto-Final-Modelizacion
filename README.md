# Impacto en la salud mental de la degradación del entorno estatal (2010-2019)

Proyecto final de la asignatura de Modelización (UPM, curso 2025-2026), de **David Martínez Heredero** y **Álvaro Justo Benito**.

Un sistema de inferencia con lógica difusa, en Ciao Prolog y RFuzzy, que mide distintos riesgos del entorno de un país. En lugar de responder sí o no, cada afirmación tiene un grado de verdad entre 0 y 1. Los resultados se comparan después con datos de salud mental.

## Documentos

| Archivo | Qué es |
| :--- | :--- |
| [Memoria-Modelizacion.docx](Memoria-Modelizacion.docx) | Metodología, diseño del modelo, consultas, interpretación de resultados, conclusiones y bibliografía |
| [Presentacion-Modelizacion.pptx](Presentacion-Modelizacion.pptx) | Apoyo visual de la exposición |
| [Modelizacion.pl](Modelizacion.pl) | Base de datos, funciones de pertenencia y reglas |
| [Datos/](Datos) | Hojas de cálculo depuradas |

## Modelo

Nueve países (Argentina, Brasil, España, Grecia, Italia, Libia, Siria, Venezuela y Yemen) durante diez años: 90 observaciones de ocho variables.

| Riesgo | Se activa con |
| :--- | :--- |
| Geopolítico | alerta (índice de Estados Frágiles) |
| Fractura de estado | alerta y pobre |
| Pobreza | pobre y capital humano bajo |
| Urbano | estado precario y población urbana alta |
| Climático | sequía extrema y pobre |
| Sanitario | sanidad precaria y aislamiento social |

Las condiciones se combinan con el mínimo.

## Algunos resultados

- **Brasil:** el riesgo urbano llega a 1,0 en 2016.
- **Grecia:** el riesgo urbano sube hasta 0,63 en 2017 y después baja.
- **Venezuela:** el riesgo de fractura de estado llega a 0,92 en 2019.
- **Libia:** el riesgo geopolítico pasa de 0,15 en 2010 a 1,0 desde 2015.

Al comparar con los datos oficiales de salud mental, nuestra interpretación es que en los estados en colapso hay subregistro: reflejan más la capacidad de diagnóstico que el sufrimiento de la población.

## Fuentes

Fragile States Index (Fund for Peace), Penn World Table 11.0, World Bank (camas hospitalarias, población urbana y apoyo social, este último de encuestas de Gallup), Climate Change Knowledge Portal (clima) e IHME, Global Burden of Disease 2019 (salud mental).

## Cómo ejecutarlo

Con [Ciao Prolog](https://ciao-lang.org) y el paquete `rfuzzy`:

```prolog
?- use_module('Modelizacion.pl').
?- riesgo_geopolitico(Pais, Valor).
```

Las consultas de la memoria se hicieron con la interfaz web de RFuzzy.

## Limitaciones

- Algunos valores de la memoria (sobre todo los que dependen de la pobreza y el riesgo sanitario de Yemen) no coinciden con los que da este `Modelizacion.pl`: se obtuvieron con otra versión de los umbrales.
- Donde faltaban datos se conservó el último disponible o se hizo una aproximación. En Libia, el PIB per cápita y el capital humano son fijos toda la década.
