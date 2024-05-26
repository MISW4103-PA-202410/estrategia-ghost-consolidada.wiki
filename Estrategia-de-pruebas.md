# Aplicación Bajo Pruebas

### 1.1 Nombre Aplicación:
> > Ghost

### 1.2 Versión:
> > 5.82

### 1.3 Descripción:

> > Ghost es una plataforma de gestión de contenido diseñada para ayudar a los negocios a crear, organizar y publicar contenido de manera eficiente. Además de permitir la carga y publicación de contenido, Ghost ofrece integraciones con una variedad de aplicaciones que pueden mejorar la experiencia de los clientes y miembros de un negocio. Estas integraciones pueden incluir herramientas de análisis de datos, sistemas de gestión de relaciones con los clientes (CRM), servicios de correo electrónico y más. En resumen, Ghost no solo es una herramienta para crear y compartir contenido, sino que también facilita la conexión con otras aplicaciones para ofrecer servicios más completos y personalizados a los usuarios.

### 1.4 Funcionalidades Core:

> > - Administrar Posts

> > - Administrar Pages

> > - Administrar Tags

> > - Administrar Members

> > - Import Member

> > - Integración apps externas

### 1.5 Diagrama Arquitectura:
![image](https://github.com/MISW4103-PA-202410/estrategia-ghost-consolidada/assets/78060233/330ab4b9-1dfd-4318-9983-c7acc46441e0)

### 1.6 Diagrama de Contexto:
![image](https://github.com/MISW4103-PA-202410/estrategia-ghost-consolidada/assets/78060233/b6fdc8d8-4c4c-4689-b1cc-6acab3cbd90b)

[diagrama original](https://app.diagrams.net/#G1Otwicxm8vL70rHe9_8OUbXwcHMoXHNjo#%7B%22pageId%22%3A%22aWBzX_QqxocskS6puaMQ%22%7D)

### 1.7 Modelo de Datos:
![image](https://github.com/MISW4103-PA-202410/estrategia-ghost-consolidada/assets/78060233/4555e4ba-b675-4359-96c6-4664851f2585)

[digrama original](https://app.diagrams.net/#G1Otwicxm8vL70rHe9_8OUbXwcHMoXHNjo#%7B%22pageId%22%3A%22Gij66J_ajJBanQyayXbo%22%7)

### 1.8 Modelo de Dominio:
![image](https://github.com/MISW4103-PA-202410/estrategia-ghost-consolidada/assets/78060233/102adb23-9a27-4650-81b9-eab28f1bce77)

### 1.9 Modelo de GUI:
![image](https://github.com/MISW4103-PA-202410/estrategia-ghost-consolidada/assets/78060233/dc7cb8b9-8d99-4451-96ae-a823b8b42e45)

# 2 Contexto de la estrategia de pruebas
### 2.1 Objetivos

> > **Alcanzar una cobertura de prueba adecuada:** Priorizar las pruebas en las áreas críticas y de alto riesgo del sistema. Se deben identificar y priorizar los casos de prueba para garantizar una cobertura suficiente de las funcionalidades clave del producto.

> > **Validar la funcionalidad principal del sistema::** Establecer casos de prueba para validar la funcionalidad principal del sistema y asegurarse de que todas las características clave estén implementadas correctamente. Garantizar que el sistema cumpla con las expectativas del usuario final.

> > **Garantizar la usabilidad y la experiencia del usuario:** Realizar pruebas de usabilidad para evaluar la facilidad de uso del sistema y garantizar una experiencia del usuario satisfactoria. Incluir pruebas de navegación y diseño de interfaz de usuario.

> > **Identificación Problemas Críticos:** Detectar defectos en términos de bugs que comprometan las funcionalidades principales de la aplicación para alertar al equipo de desarrollo de errores críticos y priorizar su solución.

> > **Identificación Problemas Críticos:** Detectar defectos en términos de bugs que comprometan las funcionalidades principales de la aplicación para alertar al equipo de desarrollo de errores críticos y priorizar su solución.

> > **Evaluación de Infraestructura:** Evaluar el cumplimiento de requerimientos no funcionales básicos como el rendimiento, la mantenibilidad y disponibilidad a través de pruebas automáticas y análisis estático para asegurar un mínimo de calidad del proyecto.



# 2.2 Duración de la iteración de pruebas: 

> > El tiempo de la iteración será de 8 semanas. El esfuerzo disponible se divide entre 8 horas hombre para 4 ingenieros por semana, resultando en un total de 256 horas.

### 2.3 Presupuesto de pruebas:

#### 2.3.1 Recurso Humano:
> >  1er Ingeniero: Ingeniero Industrial y de Sistemas y computación con altos conocimientos en análisis de datos y estadística. Conocimiento en el desarrollo de software y automatización de pruebas.
> > Habilidades Clave:
> >  - Análisis de datos
> >  - Estadística Inferencial
> >  - Automatización de modelos
> >  - Conocimientos en Cucumber y puppeteer
> >  - Proactivo y apasionado

> >  2do Ingeniero: Ingeniero de Sistemas y Computación con altos conocimientos en desarollo de software y despliegue continuo.
> > Habilidades Clave:
> >  - Optimización de algoritmos
> >  - Conocimientos en Kraken Node
> >  - Análisis de datos
> >  - Conocimientos en Backstop para análisis de imagenes

> >  3er Ingeniero: Ingeniero de sistemas y computación con altos conocimientos en automatización e integración de inteligencia artificial
> > Habilidades Clave:
> >  - Desarrollo de algoritmos de inteligencia artificial
> >  - Implementación de sistemas automatizados
> >  - Integración de tecnologías de machine learning
> >  - Optimización de procesos mediante IA
> >  - Análisis y procesamiento de datos

> >  4to Ingeniero: Ingeniero de Sistemas y Computación con experiencia en desarrollo de software usando TDD y pruebas de integración.
> > Habilidades Clave:
> >  - Conocimientos en Cucumber y puppeteer.
> >  - Conocimiento en tácticas de arquitectura y patrones de diseño.
> >  - Experiencia en despliegues en nube.
> >  - Experiencia con metodologías ágiles de desarrollo de software.

#### 2.3.2 Recursos Computacionales

> >   - Computador MacBook Air, con sistema operativo macOS 12.6.8, con procedaro intel Core i5 de dos nucleos, 8 GB de memoria RAM, 256 GB de memoria en disco y con pantalla de 13 pulgadas. Este equipo es ideal para procesar pruebas de regresión visual, de genración de datos y pruebas de Extremo a Extremo. Será el computador personal utilizado para la ejecución de la estrategia del ingeniero 1.

> >   - Computador con Ryzen 7 5700G y gráfica 4060 TI de 16 GB, 32 GB de RAM, y almacenamiento de 1 TB en disco SSD. Este equipo, con su potente procesador de ocho núcleos y tarjeta gráfica de alta gama, es ideal para tareas de procesamiento intensivo, como pruebas de rendimiento, simulaciones complejas, y desarrollo de aplicaciones de inteligencia artificial. Será el computador personal utilizado para la ejecución de la estrategia del ingeniero 3.

> >   - Computador con CPU Intel Core i3 12100KF y gráfica 4060 de 8 GB, 32 GB de RAM, y almacenamiento de 3 TB en disco SSD. Este equipo, con su potente procesador de ocho núcleos y tarjeta gráfica de alta gama. Este equipo cumple con requisitos mínimos para ejecución de pruebas de regresión visual, pruebas E2E y otro tipo de pruebas automatizadas. Será el computador personal utilizado para la ejecución de la estrategia del ingeniero 4.

> >   - 20 USD en créditos para aprovechar la nube de GCP. En esta se puede desplegar la ABP para que los integrantes realicen sus pruebas a una misma instancia y en un entorno separado.

#### 2.3.3 Recursos Económicos para la contratación de servicios/personal:

> > Dado el presupuesto disponible no se utilizaran servicios externos.

### 2.4 TNT (Técnica, Nivel, y Tipos)
| Técnica                                    | Nivel           | Tipo                  | Descripción                                                                                                                        | Objetivo                               |
|--------------------------------------------|-----------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| Manuales                                   | Sistema/integración | Funcional             | Pruebas manuales realizadas para las funcionalidades principales y secundarias de la aplicación, con el objetivo de entender el funcionamiento y valor de la aplicación | Validar la funcionalidad principal del sistema |
| Automatizada                               | Unidad           | Funcional             | Pruebas Unitarias Automatizadas que prueben de manera unitaria operaciones fundamentales de componentes como: post, page y tag. Usando APIs de automatización | Alcanzar una cobertura de prueba adecuada |
| Reconocimiento                             | Sistema          | Caja negra            | Pruebas de reconocimiento usando monkey-testing y aislamiento sobre las funcionalidades core de la aplicación para evaluar flujos de trabajo poco probables | Validar la funcionalidad principal del sistema |
| VRT                                        | Sistema          | Caja negra            | Pruebas automatizadas de regresión visual que comparan la evaluación de la interfaz GUI en diferentes versiones de Ghost           | Garantizar la usabilidad y la experiencia del usuario |
| Extremo a Extremo                          | Integración      | Funcional             | Pruebas automatizadas de integración para validar la interacción entre los diferentes módulos del sistema. Usando APIs de automatización | Validar la funcionalidad principal del sistema |
| Extremo a Extremo Basado en validación de datos | Sistema          | Enfoque positivo/negativo | Pruebas automatizadas basadas en la validación de flujos de la aplicación a través de diferentes pools de datos                     | Validar la funcionalidad principal del sistema |
| Automatizada                               | Aceptación       | Enfoque positivo/negativo | Pruebas automatizadas que validan la integración de Ghost con aplicaciones externas, utilizando casos de prueba que verifican la funcionalidad esperada y los flujos de trabajo normales de la integración | Validar la funcionalidad principal del sistema |
| Rendimiento                                | Sistema          | Funcional             | Pruebas automatizadas que simulan situaciones de requerimientos no funcionales como disponibilidad y rendimiento                     | Evaluación de Infraestructura          |


### 2.5 Distribución de Esfuerzo
| Técnica                                     | Descripción                                                                                                                               | Esfuerzo | 1        | 2         | 3         | 4        | 5         | 6        | 7         | 8         |
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|----------|----------|-----------|-----------|----------|-----------|----------|-----------|-----------|
| Manuales                                    | Pruebas manuales realizadas para las funcionales principales y secundarias de aplicación, con el objetivo de entender el funcionamiento y valor de la aplicación | 10       | 10 Horas |           |           |          |           |          |           |           |
| Automatizada                                | Pruebas Unitarias Automatizadas que prueben de manera unitaria operaciones fundamentales de componentes como: post, page y tag. Usando APIS de automatización | 40       |          | 20 Horas  | 20 Horas  |          |           |          |           |           |
| Reconocimiento                              | Pruebas de reconocimiento usando monkey-testing y aislamiento sobre las funcionalidades core de la aplicación para evaluar flujos de trabajo poco probables | 20       | 10 Horas | 10 Horas  |           |          |           |          |           |           |
| VRT                                         | Pruebas automatizadas de regresión visual que compare la evaluación de la interfaz GUI en diferentes versiones de ghost                  | 15       |          |           | 15 Horas  |          |           |          |           |           |
| Extremo a Extremo                           | Pruebas automatizadas de integración para validar la interacción entre los diferentes módulos del sistema. Usando APIS de automatización | 60       |          |           |           | 20 Horas | 20 Horas  |          |           |           |
| Extremo a Extremo Basado en validación de datos | Pruebas automatizadas basadas en la validación de flujos de la aplicación a través de diferentes pools de datos                         | 60       |          |           |           |          | 20 Horas  | 20 Horas | 20 Horas  |           |
| Automatizada                                | Pruebas automatizadas que validan la integración de Ghost con aplicaciones externas, utilizando casos de prueba que verifican la funcionalidad esperada y los flujos de trabajo normales de la integración | 20       |          |           |           |          |           |          |           | 20 Horas  |
| Rendimiento                                 | Pruebas automatizadas que simulan situaciones de requerimientos no funcionales como disponibilidad y rendimiento                         | 31       |          |           |           |          |           | 15 Horas | 16 Horas  |           |


