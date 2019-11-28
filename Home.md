# Documentación proyecto HCEU

* **Versión del documento:** 0.1
* **Autor:** Jaime Alberto Ramirez Castillo <jarcastillo@indracompany.com>
* **Compañía:** Indra Colombia.
* **Fecha:** 2019-11-27

## Definición:

En este documento se detalla la documentación asociada a los procesos que soportan la operación de los distintos modulos de **OneSait** y que se ejecutan a nivel de capa del **ESB Mirth Connect**[^1].

El contenido de esta documentación sirve para especificar la relación directa entre los servicios que expone y consume **OneSait** cuyo flujo de mensajería es soportado por los canales desarrollados en el **ESB Mirth Connect**, detallando la lógica funcional de cada [grupo](#Grupos) de servicios y las especificaciones técnicas de cada [canal](#Canales) de los mismos.

Este documento ha sido redactado para facilitar la comprensión de desarrolladores y/o analistas, responsables de la implementación, soporte y mejora de los servicios de **OneSait** sobre la plataforma **Mirth Connect** .

## Estructura general.

La arquitectura de servicios que relaciona los servicios **OneSait** con la plataforma **Mirth Connect** se detalle en la siguiente Imagen: 

![OneSait_Mirth](https://user-images.githubusercontent.com/58235003/69813405-21ff6480-11c0-11ea-9eac-3e0d04bf4f4f.png)

### Grupos.

Los grupos son agrupaciones de canales que permiten organizar la *visualización, despliegue y activación* de los mismos. Para los servicios de **OneSait** se han creado los siguientes grupos:

- [MPI](https://github.com/jarcastillo/HCEU_Bogota/wiki/MPI): Grupo con los canales que permiten las operaciones de MPI de **OneSait**
- [Formua Medica](https://github.com/jarcastillo/HCEU_Bogota/wiki/Formula): Grupo con los canales que permiten la registrar la traza del ciclo de vida de una fórmula médica (desde la prescripción hasta la dispensación) ambulatoria  de medicamentos en **OneSait**
- [HCEU](https://github.com/jarcastillo/HCEU_Bogota/wiki/HCEU): Grupo con los canales que permiten la administración de la historia clínica electrónica de un paciente en **OneSait**

***En cada grupo se detallaran los flujos funcionales de cada servicio y los canales que lo soportan***

En canales ponemos la data detallando como funciona un canal


### Canales.

Los canales son la base de las operaciones de la plataforma **ESB Mirth Connect**, estos permiten controlar el flujo de la [mensajería](#Mensajería) para consumir y exponer servicios de **OneSait**. La siguiente imagen detalla la arquitectura lógica de cada canal.

![Modelo_generico_ESB](https://user-images.githubusercontent.com/58235003/69819838-b58b6200-11cd-11ea-8c73-1fc00f958cd5.png)

Por cada canal documentado se vera lo siguiente:

1. *Script Globales*: Scripts genericos que se aplican en diversas instancias de todos los canales desarrollado en **Mirth Connect**.
   - Deploy: Script que se ejecuta al desplegar el canal
   - Preprocessor: Script que se ejecuta de forma _previa_ a procesar cada mensaje entrante al canal
   - Postprocessor: Script que se ejecuta de forma _posterior_ a cada mensaje que entra al canal 
   - Undeploy: Script que se ejecuta al bajar de operación un canal
2. *Script de Canal*: Scripts particulares a cada canal en diferentes etapa de su ciclo de vida.
   - Deploy: Script que se ejecuta al desplegar el canal
   - Preprocessor: Script que se ejecuta de forma _previa_ a procesar cada mensaje entrante al canal
   - Postprocessor: Script que se ejecuta de forma _posterior_ a cada mensaje que entra al canal 
   - Undeploy: Script que se ejecuta al bajar de operación un canal
3. *Fuente (cardinalidad 1)*: Detalle de la fuente del canal.
   - Conector: Detalle del tipo de conector utilizado como _access point_ del canal
   - Filtros: Detalle de las reglas que indica si un mensaje debe ser o no filtrado
   - Transformadores: Detalle de los pasos (estos puede involucrar modificar la mensajería entrante) previo a que se ejecuten los destinos
   - Response: Detalle de la respuesta final que da el canal
4. *Destinos (cardinalidad n)*: Detalle de todos los destinos que tiene un canal.
   - Conector: Detalle del tipo de conector que consume cada destino
   - Filtros: Detalle de las reglas que indica si un mensaje debe ser o no ser consumido por el conector de destino
   - Transformadores: Detalle de los pasos (estos puede involucrar modificar la mensajería entrante) previo a que se ejecuten el conector destino
   - Response: Detalle del procesamiento que se obtiene posterior al consumo del conector destino 
5. *Recursos Externos*: Detalle de todos los archivos externos que utiliza el canal (Configuración, operación, etc..)

### Mensajería.

La mensajería que recibe en sus servicio **OneSait** y que es orquestado por el **ESB Mirth Connect** son parte de la familia de estándares [HL7](https://www.hl7.org/)

1. v2.x: Versión del estándar para los servicios de Fórmula y Agenda de **OneSait**
2. CDA v3 R2: Versión del estándar para los servicios de historia clínica electrónica Unificada
3. FHIR: Versión del estándar para los servicios de -Health Data_ y _MPI_


[^1]: Tambien conocido como [Nextgen Connect](https://www.nextgen.com/products-and-services/integration-engine).