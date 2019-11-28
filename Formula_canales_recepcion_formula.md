# CANAL: GESTOR-FORMULA-MEDICA - Documentación OneSait.

* **Versión del documento:** 0.1
* **Autor:** Jaime Alberto Ramírez Castillo <jarcastillo@indracompany.com>
* **Compañía:** Indra Colombia.
* **Fecha:** 2019-11-28

## Definición:

En este documento se detalla la documentación de los procesos que se ejecutan en el canal GESTOR-FORMULA-MEDICA para soportar la operación de recepción de fórmula médica en **OneSait**.

El contenido de esta documentación sirve para especificar la relación directa entre el servicio de recepción de fórmula medica que expone el **ESB Mirth Connect**, el cual valida los requerimientos mínimos que el sistema externo debe cumplir (Token, Catálogos y estructura del mensaje [OMP_O09](https://github.com/jarcastillo/HCEU_Bogota/wiki/Formula_mensajeria_OMP_O09)), ademas de consumir el servicio de **OneSait** de almacenar él alta de fórmula médica en el Gestor si se cumple los pre-requisitos definidos en el canal.

Este documento ha sido redactado para facilitar la comprensión de desarrolladores y/o analistas, responsables de la implementación, soporte y mejora del servicio de recepción de fórmula médica del módulo de medicamentos de **OneSait**.

## Detalle del canal.

1. *Nueva prescripción*: Operación realizada por el HIS en la cual crea una nueva fórmula medica para su dispensación local o externa. 
   - Operación: El detalle de la operación la define la siguiente Imagen
   - Canales: Los canales asociados con la operación son los siguientes
     - [RECEPCION_FORMULA_MEDICA](https://github.com/jarcastillo/HCEU_Bogota/wiki/Formula_canales_recepcion_formula): canal que expone el servicio de recepción de Formulas medicas para ser consumido por los HIS
     - [GESTOR-FORMULA-MEDICA](https://github.com/jarcastillo/HCEU_Bogota/wiki/Formula_canales_gestor_formula): canal que consume los servicios que expone **OneSait** en su modulo de Fórmula Médica
