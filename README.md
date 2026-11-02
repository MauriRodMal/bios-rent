![BIOS Rent](images/Banner-BIOSRENT.png)

# BIOS Rent

Sistema de gestión de alquiler de vehículos desarrollado como proyecto académico en el marco de la carrera Analista de Sistemas del Instituto BIOS.

El proyecto se centra en el análisis y diseño de un sistema informático para gestionar clientes, empleados, vehículos, sucursales y alquileres, definiendo los requerimientos funcionales, las reglas de negocio y las restricciones necesarias para organizar las operaciones de una empresa de alquiler de vehículos.

## Funcionalidades

### Gestión de clientes y usuarios

- Identificación y descripción de los actores que interactúan con el sistema.
- Definición de las responsabilidades de clientes y empleados.
- Modelado de usuarios y sus relaciones con las funcionalidades del sistema.

### Gestión de vehículos y sucursales

- Administración de la información de los vehículos.
- Modelado de sucursales y su relación con los empleados y los vehículos.
- Definición de restricciones relacionadas con las matrículas, los identificadores y la ubicación de los vehículos.

### Gestión de alquileres

- Modelado del proceso de alquiler de vehículos.
- Definición de las fechas de inicio y devolución, y la cantidad de días contratados.
- Determinación de los importes asociados al alquiler, la garantía, el seguro y las multas.
- Definición de reglas de negocio para las devoluciones, los atrasos y el cálculo de los importes.
- Establecimiento de restricciones para garantizar la consistencia de las operaciones.

### Análisis y diseño del sistema

- Identificación y descripción de actores.
- Especificación de requerimientos funcionales y no funcionales.
- Elaboración de casos de uso en alto nivel.
- Desarrollo del diagrama de casos de uso.
- Modelado conceptual del sistema y definición de sus restricciones.
- Elaboración de diagramas de comportamiento, contratos de software y diagramas de clases de diseño.
- Aplicación de patrones de diseño para favorecer el desacoplamiento y la mantenibilidad.
- Investigación de testing y definición de pruebas previstas para funcionalidades del sistema.
- Planificación del proyecto y análisis de riesgos.

## Documentación

La documentación del proyecto se organiza en dos entregas que abarcan el análisis, el diseño y las investigaciones relacionadas con la solución propuesta.

- [BIOS Rent — Primera parte de la documentación (PDF)](images/Bios-Rent-PrimeraParte.pdf)
- [BIOS Rent — Segunda parte de la documentación (PDF)](images/Bios-Rent-SegundaParte.pdf)

## Estado del proyecto

Proyecto académico de análisis y diseño de sistemas. La documentación se desarrolla por etapas e incluye el análisis de requerimientos, el modelado del sistema, el diseño de la solución y la investigación de aspectos relevantes para su futura implementación.

## Diagramas

### Modelo conceptual

El modelo conceptual representa las principales entidades del sistema, sus atributos, relaciones y restricciones de negocio.

![Modelo conceptual de BIOS Rent](images/MC.PNG)

### Diagrama de comunicación

Representa las interacciones entre los objetos involucrados en el proceso de alquiler de vehículos, mostrando los mensajes intercambiados y el orden de ejecución de las operaciones.

![Diagrama de comunicación de alquiler](images/Diagrama-Comunicacion-Alquiler.PNG)

### Diagrama de clases de diseño

Representa una vista parcial de la estructura del software, incluyendo las clases, sus atributos, operaciones y relaciones. Este modelo sirve como base para organizar los componentes de la solución propuesta.

![Diagrama de clases de diseño de BIOS Rent](images/Diagrama-Diseño.PNG)

### Patrón de diseño Factory

Se presenta un ejemplo del patrón Factory aplicado a la creación de controladores. Su propósito es desacoplar la creación de instancias de las clases que las utilizan, facilitando el mantenimiento y los posibles cambios en la implementación.

![Patrón Factory en BIOS Rent](images/Patron-Fabrica.PNG)

## Autor

**Mauricio Rodriguez**

GitHub: [@MauriRodMal](https://github.com/MauriRodMal)

Repositorio: [BIOS Rent](https://github.com/MauriRodMal/bios-rent)

---

<p align="center">
  <img src="images/Car-Rent.jpg" alt="BIOS Rent - Sistema de alquiler de vehículos" width="100%">
</p>
