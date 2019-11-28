# Fórmula Médica - Documentación.

* **Versión del documento:** 0.1
* **Autor:** Jaime Alberto Ramírez Castillo <jarcastillo@indracompany.com>
* **Compañía:** Indra Colombia.
* **Fecha:** 2019-11-28

## Definición:

En este documento se detalla la documentación asociada a los procesos que soportan la operación de Gestión de Medicamentos **OneSait** y que se ejecutan a nivel de capa del **ESB Mirth Connect**[^1].

El contenido de esta documentación sirve para especificar la relación directa entre los servicios de Fórmula Médica que expone y consume **OneSait** cuyo flujo de mensajería es soportado por los canales desarrollados en el **ESB Mirth Connect** detallando la lógica de los servicios y sus especificaciones técnicas.

Este documento ha sido redactado para facilitar la comprensión de desarrolladores y/o analistas, responsables de la implementación, soporte y mejora de los servicios del gestor de medicamentos de **OneSait** sobre la plataforma **Mirth Connect** .

## Servicios Fórmula Médica.

1. *Nueva prescripción*: Operación realizada por el HIS en la cual crea una nueva fórmula medica para su dispensación local o externa. 
   - Operación: El detalle de la operación la define la siguiente Imagen
   - Canales: Los canales asociados con la operación son los siguientes
              - [RECEPCION_FORMULA_MEDICA](hhttps://github.com/jarcastillo/HCEU_Bogota/wiki/Formula_canales_recepcion_formula): canal que se expone el servicio de recepción de Formulas medicas para ser consumido por los HIS
              - [GESTOR-FORMULA-MEDICA](hhttps://github.com/jarcastillo/HCEU_Bogota/wiki/Formula_canales_gestor_formula): canal que se consume los servicios que expone **OneSait** en su modelo de Fórmula Médicas
