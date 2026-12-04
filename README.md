# FUENTE DE ALIMENTACIÓN MULTISALIDA

### Diseño electrónico, desarrollo de PCB y diseño mecánico

<p align="center">
  **PROYECTO 1 – FUENTE DE ALIMENTACIÓN**

  Proyecto de Ingeniería Electrónica

  Universidad Tecnológica de Pereira (UTP)
<p align="center">
  <img src="DISEÑO_MECÁNICO/NOMBRE_DE_LA_IMAGEN.png"
       alt="Diseño de la fuente de alimentación multisalida"
       width="750">
</p>
---

## 1. Descripción general del proyecto

La fuente de alimentación multisalida es un proyecto de diseño electrónico enfocado en el desarrollo de una fuente capaz de proporcionar múltiples niveles de tensión continua regulada para aplicaciones electrónicas y de laboratorio.

El sistema propuesto recibe una entrada de 115 V AC y utiliza un transformador para reducir la tensión a aproximadamente 18 V AC. Posteriormente, esta tensión se rectifica y filtra para obtener un bus de alimentación de aproximadamente 24 V DC, que suministra energía a las diferentes etapas de regulación DC-DC.

El diseño integra cinco niveles de tensión de salida, incluyendo salidas positivas fijas, una salida positiva ajustable y una salida negativa.

El proyecto también incluye el diseño completo de los esquemáticos electrónicos, el desarrollo del diseño de la PCB en Altium Designer, la selección de componentes y una carcasa mecánica modelada en Autodesk Fusion 360.

**El proyecto se presenta como una propuesta de diseño electrónico. La PCB no ha sido fabricada y el sistema no ha sido sometido a validación física ni experimental.**

## 2. Objetivos del proyecto

### Objetivo general

Diseñar una fuente de alimentación multisalida que integre etapas de conversión AC-DC y regulación DC-DC para proporcionar diferentes niveles de tensión continua destinados a aplicaciones electrónicas.

### Objetivos específicos

- Diseñar la etapa de conversión AC-DC, incluyendo transformación de tensión, rectificación y filtrado.
- Desarrollar los circuitos de regulación DC-DC para los niveles de tensión requeridos.
- Diseñar los esquemáticos electrónicos y el diseño de la PCB utilizando Altium Designer.
- Seleccionar y documentar los componentes electrónicos necesarios para el diseño propuesto.
- Desarrollar una carcasa mecánica utilizando Autodesk Fusion 360.
- Elaborar la documentación técnica y el manual de usuario del sistema propuesto.

## 3. Arquitectura del sistema

La fuente de alimentación está organizada en tres bloques funcionales principales:

### 3.1. Etapa de conversión AC-DC

La etapa de entrada está diseñada para recibir una alimentación primaria de 115 V AC y utilizar un transformador con una salida secundaria de 18 V AC.

La tensión secundaria se rectifica mediante un puente rectificador y se filtra utilizando condensadores electrolíticos, generando un bus de tensión continua de aproximadamente 24 V DC para las siguientes etapas de regulación.

### 3.2. Etapas de regulación DC-DC

El bus de tensión continua alimenta diferentes circuitos de regulación diseñados para proporcionar las tensiones de salida requeridas.

Estas etapas incluyen reguladores de tensión positiva fija, un regulador de tensión positiva ajustable y un regulador de tensión negativa.

### 3.3. Conexiones externas

La etapa de conexiones externas proporciona los terminales de salida y las conexiones de interfaz de usuario contempladas en el diseño, permitiendo identificar y utilizar los diferentes niveles de tensión disponibles.

## 4. Especificaciones eléctricas

Las especificaciones de salida propuestas son las siguientes:

| Salida | Tensión | Corriente máxima de diseño |
|:---:|:---:|:---:|
| 1 | +12 V DC | 5 A |
| 2 | +5 V DC | 5 A |
| 3 | +3.3 V DC | 3 A |
| 4 | +1.25 V a +15 V DC | 3 A |
| 5 | -12 V DC | 1 A |

*Estos valores corresponden a las especificaciones de diseño. No han sido verificados experimentalmente y no se ha establecido que todas las salidas puedan operar simultáneamente a sus corrientes máximas.*

## 5. Diseño electrónico

El diseño electrónico fue desarrollado en **Altium Designer**, utilizando una estructura jerárquica de esquemáticos para organizar las diferentes etapas funcionales.

El proyecto incluye los siguientes documentos esquemáticos:

- `000_Hierarchical.SchDoc`: organización jerárquica principal del diseño electrónico.
- `100_AC-DC.SchDoc`: etapa de conversión AC-DC, rectificación y filtrado.
- `200_DC-DC.SchDoc`: circuitos de regulación de tensión DC-DC.
- `300_Externals.SchDoc`: terminales externos y conexiones de salida.

El proyecto también incluye una lista de materiales (BOM), que contiene las referencias de los componentes y la información de las piezas seleccionadas.

## 6. Diseño de la PCB

La placa de circuito impreso fue desarrollada en Altium Designer, integrando los componentes y las conexiones correspondientes a la fuente de alimentación propuesta.

### Especificaciones de la placa

| Parámetro | Especificación de diseño |
|---|---|
| Dimensiones de la placa | 180.467 mm × 123.571 mm |
| Número de capas | 2 |
| Material base | FR-4 |
| Espesor de la placa | 1.6 mm |
| Espesor del cobre | 1 oz |
| Máscara antisoldante | Roja |
| Serigrafía | Blanca |
| Acabado superficial | HASL libre de plomo |
| Componentes | 96 |

**Archivo del proyecto PCB:** `Main_PCB_V1R0_DDMMYY.PcbDoc`

La PCB constituye un entregable de diseño y no ha sido fabricada físicamente.

## 7. Diseño mecánico

La carcasa mecánica fue modelada utilizando **Autodesk Fusion 360**.

La propuesta de carcasa contempla la distribución física de la tarjeta electrónica y de los componentes externos necesarios para la interacción con el usuario.

El diseño mecánico incluye:

- Estructura de la carcasa y tapa.
- Panel frontal con terminales de salida.
- Control de tensión ajustable.
- Indicador de tensión.
- Interruptor de encendido.
- Conector de entrada de alimentación AC en la parte posterior.
- Aberturas de ventilación.

El modelo mecánico representa la configuración física propuesta para la fuente de alimentación.

## 8. Herramientas de desarrollo

| Software / Herramienta | Aplicación |
|---|---|
| Altium Designer | Diseño de esquemáticos electrónicos y PCB |
| Autodesk Fusion 360 | Modelado de la carcasa mecánica |
| Git | Control de versiones |
| GitHub | Repositorio del proyecto y documentación |
| Overleaf | Elaboración del manual de usuario |

## 9. Estructura del repositorio

El repositorio está organizado en dos directorios principales:

- **DOCUMENTACIÓN:** especificaciones técnicas, requisitos, diagramas, documentación de componentes y manual de usuario.
- **PCB:** archivos de diseño electrónico, documentos esquemáticos, diseño de la PCB y recursos asociados al proyecto de Altium.

El directorio de documentación incluye las especificaciones del proyecto, los requisitos funcionales y no funcionales, las restricciones de diseño, los diagramas del sistema y el manual de usuario.

## 10. Documentación de usuario

El manual de usuario proporciona una descripción detallada de la fuente de alimentación propuesta, incluyendo su arquitectura, etapas de conversión y regulación, diseño de la PCB, carcasa mecánica, conexiones externas y consideraciones de seguridad.

**[Consultar el manual de usuario – PDF](DOCUMENTACIÓN/Manual_Usuario_Fuente_Multisalida/Manual_Usuario_Fuente_Multisalida.pdf)**

## 11. Estado del proyecto

| Actividad de desarrollo | Estado |
|---|---|
| Arquitectura del sistema | Completada |
| Diseño de esquemáticos electrónicos | Completado |
| Selección de componentes | Completada |
| Diseño de la PCB | Completado |
| Modelado de la carcasa mecánica | Completado |
| Documentación técnica | Completada |
| Manual de usuario | Completado |
| Fabricación de la PCB | No realizada |
| Ensamblaje del hardware | No realizado |
| Validación experimental | Pendiente |

## 12. Información del proyecto

**Proyecto:** Proyecto 1 – Fuente de alimentación multisalida  
**Institución:** Universidad Tecnológica de Pereira (UTP)  
**Repositorio:** `Project_1_Power_Supply`  
**Software principal de diseño:** Altium Designer y Autodesk Fusion 360

---

*Este repositorio documenta el diseño electrónico y mecánico de la fuente de alimentación multisalida propuesta.*
