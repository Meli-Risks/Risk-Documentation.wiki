*Última Actualización: Noviembre de 2023*

---

## Tabla de Contenidos

1. [**Presentación del Desafío**](#1-presentación-del-desafío)
   - [1.1. Descripción del Proyecto](#11descripción-del-proyecto)
   - [1.2. Desarrollo del Sistema](#12-desarrollo-del-sistema)

2. [**Introducción**](#2-introducción)
   - [2.1. Propósito](#21-propósito)
   - [2.2. Alcance](#22-alcance)

3. [**Visión general de la aplicación**](#3-visión-general-de-la-aplicación)
   - [3.1. Arquitectura](#31-arquitectura)
     - [3.1.1. Arquitectura del Backend](#311-arquitectura-del-backend)
     - [3.1.2. Arquitectura del Frontend](#312-arquitectura-del-frontend)
   - [3.2. Tecnologías y Bibliotecas](#32-tecnologías-y-bibliotecas)
   
   - [3.3. Bases de Datos](#33-bases-de-datos)
     - [3.1. Seguridad](#34-seguridad)
     - [3.2. Manejo de Errores](#35-puntos-de-acceso-de-la-api)

4. [**Estructura del Código**](#4-arquitectura-hexagonal)
    - [4.1. Capa de dominio](#41-capa-de-dominio)
    - [4.2. Capa de infraestructura](#42-capa-de-infraestructura)
    - [4.2. Capa de aplicación](#43-capa-de-aplicación)

5. [**Despliegue y Arquitectura**](#5-despliegue-y-arquitectura)
    - [5.1. Implementación de CI/CD utilizando Jenkins, Docker y AWS](#51-implementación-de-cicd-utilizando-jenkins-docker-y-aws)
    - [5.2. Arquitectura del sistema](#52-arquitectura-del-sistema)

6. [**Pruebas y Evaluación**](#6-pruebas-y-evaluación)
    - [6.1. Pruebas End-to-End con Karate](#61-pruebas-end-to-end-con-karate)

7. [**Diagrama Entidad Relación**](#7-diagrama-entidad-relación)

---

## 1. Presentación del Desafío

### 1.1.Descripción del Proyecto

El equipo se encuentra desarrollando una aplicación de Gestión de Riesgos de Ciberseguridad que permitirá administrar 
los riesgos asociados a proveedores relevantes de la compañía. El sistema está compuesto por un backend y un frontend, 
y debe cumplir con varios requisitos específicos, incluyendo el manejo completo de los riesgos, autenticación basada en 
JSON Web Tokens (JWT), y una relación entre riesgos, usuarios y la información de países a través de una API externa.

### 1.2. Desarrollo del Sistema

El desarrollo del sistema se centra en la gestión completa de la entidad "Riesgo", incluyendo la creación, lectura, 
actualización y eliminación (CRUD) de estos riesgos, permitiendo que estén asociados al usuario que los crea. Además, 
se integra con una API externa para obtener información sobre países.

---

## 2. Introducción

### 2.1. Propósito

Esta documentación técnica tiene como objetivo proporcionar una visión de la Aplicación de Gestión de Riesgos de 
Ciberseguridad. Esto incluye su arquitectura, diseño, detalles de implementación, así como la explicación de cómo se 
han abordado los desafíos específicos presentados en el proyecto.

### 2.2. Alcance

Esta documentación abarca todos los aspectos de la aplicación, incluyendo arquitectura, estructura del código, seguridad,
despliegue y pruebas automatizadas. Sirve como un recurso para desarrolladores, administradores del sistema y cualquier 
persona que desee comprender la aplicación.

---

## 3. Visión general de la aplicación

### 3.1. Arquitectura

#### 3.1.1 Arquitectura del Backend

La aplicación se fundamenta en una arquitectura de código limpio y hexagonal, lo que garantiza una cohesión elevada y 
una dependencia reducida entre las capas. Esto facilita la escalabilidad y el mantenimiento del sistema. La estructura 
de la aplicación se organiza en tres niveles: infraestructura, aplicación y dominio, asegurando así una clara separación
de responsabilidades.

#### 3.1.2 Arquitectura del Frontend

La aplicación frontend se basa en una arquitectura de diseño atómico implementada con React, lo que garantiza una alta 
cohesión y baja dependencia entre los componentes. Esto facilita la escalabilidad y el mantenimiento del sistema. La 
estructura de la aplicación se organiza en cinco niveles: átomos, moléculas, organismos, plantillas y páginas, 
asegurando así una clara separación de responsabilidades.

- **Átomos**: Son los componentes UI más básicos, como etiquetas, botones o entradas.
- **Moléculas**: Son agrupaciones de átomos que funcionan conjuntamente como una unidad. Un ejemplo podría ser un formulario de búsqueda.
- **Organismos**: Son conjuntos de moléculas y posiblemente átomos que conforman una sección específica de una interfaz.
- **Plantillas**: En esta etapa, el diseño comienza a tomar forma y se empieza a visualizar la estructura del contenido.
- **Páginas**: Son instancias específicas de plantillas que muestran cómo se verá la UI con contenido real.

### 3.2. Tecnologías y Bibliotecas

- **Backend:**
    - Python con Flask para la construcción del servidor.
    - SQLAlchemy para interactuar con la base de datos Postgres.
    - Flask-JWT-Extended para la autenticación basada en JWT.
    - Redis para la implementación de la cache.

- **Frontend:**
    - NodeJs y ReactJs para la construcción del frontend.
    - Atom Design para la creación de componentes y templates eficientes y reutilizables.
    - Primereact para proporcionar más de 90 componentes de interfaz de usuario de alta calidad que ayudan a implementar todos los requisitos de la interfaz de usuario con estilo.
    - Primeflex para proporcionar una biblioteca de utilidades CSS que ofrece varios ayudantes como un sistema de cuadrícula, flexbox, espaciado, elevación y más.
    - React-hook-forms para proporcionar una validación de formularios simple con React. Permite registrar componentes en el hook, lo que hace que su valor esté disponible tanto para la validación del formulario como para el envío.
    - React-router-dom para habilitar el enrutamiento del lado del cliente en la aplicación web. Permite crear un enrutador del navegador y configurar rutas.
    - Axios para realizar solicitudes HTTP basadas en promesas desde el navegador y Node.js. Soporta la API Promise, intercepta solicitudes y respuestas, transforma datos de solicitud y respuesta, cancela solicitudes y maneja automáticamente las transformaciones para los datos JSON.

### 3.3. Bases de Datos

- Se utiliza Postgres como base de datos principal para almacenar información sobre usuarios, riesgos y proveedores.
- Redis se emplea para la implementación de la caché de los países y asi evitar consumir el API en cada request, además se almacenan los tokens revocados, lo cual mejora la eficiencia y el rendimiento de la aplicación.

### 3.4. Seguridad

La aplicación se apoya en un sistema de autenticación y autorización basado en JSON Web Tokens (JWT), lo que asegura la seguridad y el control de acceso a las funcionalidades. Los JWT son un estándar abierto que define una forma compacta y autónoma de transmitir información de manera segura entre las partes como un objeto JSON. Esta información puede ser verificada y confiable porque está firmada digitalmente. Los JWT pueden ser firmados usando un secreto (con el algoritmo HMAC) o un par de claves público/privado usando RSA.

Además, se han implementado encabezados de seguridad HTTP para proteger la aplicación de diversas vulnerabilidades. Los encabezados de respuesta HTTP correctos pueden ayudar a prevenir vulnerabilidades de seguridad como Cross-Site Scripting, Clickjacking, divulgación de información y más. Algunos de los encabezados de seguridad HTTP implementados incluyen:

- **Content-Security-Policy**: Este encabezado define la política de seguridad del contenido para proteger contra los ataques de Cross-Site Scripting (XSS) y la inyección de datos.
- **Strict-Transport-Security**: Este encabezado asegura que todas las comunicaciones futuras ocurran a través de HTTPS, lo que protege contra los ataques man-in-the-middle.
- **X-Content-Type-Options**: Este encabezado es usado por el servidor para indicar a los navegadores que los tipos MIME anunciados en los encabezados Content-Type deben ser seguidos y no adivinados.
- **X-Frame-Options**: Este encabezado puede ser usado para indicar si a un navegador se le debe permitir renderizar una página en un `<frame>`, `<iframe>`, `<embed>` o `<object>`. Los sitios pueden usar esto para evitar ataques de clickjacking, asegurándose de que su contenido no esté incrustado en otros sitios.
- **X-XSS-Protection**: Este encabezado es una característica de Internet Explorer, Chrome y Safari que detiene la carga de páginas cuando detectan ataques reflejados de cross-site scripting (XSS).
- **Referrer-Policy**: Este encabezado controla cuánta información del referente (enviada a través del encabezado Referer) debe incluirse con las solicitudes.

### 3.5. Puntos de Acceso de la API

La API proporciona puntos de acceso que permiten al frontend interactuar con la aplicación. Esto incluye la creación, 
lectura, actualización y eliminación de riesgos, así como operaciones de filtrado y búsqueda. La documentación completa
de estos puntos de acceso se puede encontrar en la [documentación de la API](https://smart-risk.tech/api/v1/apidocs/) 
proporcionada por Swagger. Esta documentación proporciona detalles sobre los métodos HTTP disponibles, los parámetros 
esperados y las respuestas devueltas por cada punto de acceso.

![Swagger Overview](https://files-manager-jp.s3.us-east-2.amazonaws.com/swagger.png)
---

## 4. Arquitectura Hexagonal

El proyecto sigue los principios de la **Arquitectura Limpia**. Esto significa que el código está organizado 
en capas independientes, cada una con una responsabilidad específica. La lógica de negocio principal y las entidades de 
dominio se encuentran en la **capa de dominio**, mientras que la **capa de aplicación** orquesta el flujo de datos entre 
las capas de dominio e infraestructura. La **capa de infraestructura** maneja tareas externas como el acceso a 
datos y el registro. Al adherirse a estos principios, nuestro proyecto logra una arquitectura limpia y mantenible.

![Clean Architecture Diagram](https://comfort-stay.s3.us.cloud-object-storage.appdomain.cloud/clean-architecture.png)

### 4.1. Capa de Dominio
Esta capa contiene la lógica de negocio principal y las entidades de dominio de la aplicación. Es independiente de otras
capas y no debería tener ninguna dependencia de bibliotecas o marcos externos.

### 4.2. Capa de Infraestructura

La capa de infraestructura en un proyecto de arquitectura limpia es responsable de manejar aspectos externos como el 
acceso a datos, almacenamiento en caché y puntos de entrada. Esta capa hace uso de bibliotecas y marcos externos para 
implementar estos aspectos. Tiene una dependencia en la capa de dominio, ya que necesita interactuar con las entidades 
de dominio y la lógica de negocio.

### 4.3. Capa de Aplicación

La capa de aplicación tiene una dependencia tanto en las capas de dominio como de infraestructura. El objetivo principal 
de esta capa es contener archivos de configuración que permitan que la aplicación funcione correctamente. Estos archivos 
pueden incluir configuraciones para el acceso a datos, inyección de dependencias, transmisión de eventos, almacenamiento
en caché y otros aspectos externos.

---

## 5. Despliegue y Arquitectura

### 5.1. Implementación de CI/CD utilizando Jenkins, Docker y AWS

La integración continua (CI) y la entrega continua (CD) son prácticas fundamentales en el desarrollo de software moderno
que implican la integración regular de código y la implementación rápida y segura de aplicaciones.

En este contexto, **Jenkins** se utiliza para automatizar todo el proceso de CI/CD. Jenkins se aloja en un servidor 
**EC2 de AWS** y está vinculado a un repositorio de GitHub. Cuando se realiza un pull request a la rama dev, GitHub 
notifica a Jenkins a través de un webhook para iniciar el proceso de construcción y despliegue. A continuación se presenta 
una captura de pantalla de la consola de administración de Jenkins:

![Jenkins admin console](https://files-manager-jp.s3.us-east-2.amazonaws.com/jenkins.png)

El proceso de despliegue se detalla en el Jenkinsfile que se encuentra en el repositorio del proyecto. En este archivo, 
se define un pipeline que incluye una etapa denominada 'Deploy'. Durante esta etapa, se detienen y eliminan cualquier 
contenedor e imagen Docker previamente construidos, se crea una nueva imagen Docker a partir del Dockerfile presente en 
el repositorio y, finalmente, se inicia este contenedor.

Finalmente, los contenedores se despliegan en **EC2 de AWS**. Amazon EC2 proporciona capacidad informática escalable en 
la nube de Amazon Web Services (AWS). Al utilizar EC2, es posible aumentar o disminuir la capacidad en cuestión de 
minutos. Esto ofrece un alto nivel de flexibilidad y control sobre los recursos del sistema.

En resumen, este proceso garantiza un despliegue controlado de la aplicación en un entorno de desarrollo al 
combinar Jenkins para la automatización del CI/CD, Docker para el empaquetamiento de la aplicación y AWS para el 
alojamiento escalable.

### 5.2. Arquitectura del sistema

La arquitectura de la aplicación se compone de varios componentes clave que trabajan en conjunto para proporcionar una 
solución robusta y escalable. El backend se desarrolla utilizando Flask, un microframework de Python, que se conecta a 
una base de datos PostgreSQL para la persistencia de datos. Para mejorar el rendimiento, se utiliza una base de datos 
distribuida en Redis.

El frontend de la aplicación se construye utilizando React, una biblioteca JavaScript para construir interfaces de 
usuario. Tanto el backend como el frontend se encapsulan en contenedores Docker, lo que facilita su despliegue y 
escalabilidad.

Para proporcionar un único punto de entrada y asegurar una conexión SSL segura, se utiliza un proxy en Nginx. Además, 
la aplicación cuenta con Jenkins para gestionar el despliegue continuo. Este proceso se activa mediante un evento de 
GitHub, específicamente al hacer push a la rama dev. Jenkins lleva a cabo un proceso de construcción de la respectiva 
aplicación y empaqueta la aplicación en Docker de forma automatizada.  A continuación, se presenta un diagrama de la 
arquitectura del sistema:

![Architecture](https://files-manager-jp.s3.us-east-2.amazonaws.com/Architecture.png)
---

## 6. Pruebas y Evaluación

### 6.1. Pruebas End-to-End con Karate

Las pruebas de extremo a extremo (E2E) son fundamentales para asegurar que todos los componentes de un sistema funcionen
juntos correctamente. Estas pruebas simulan el comportamiento del usuario y verifican que el sistema completo, desde el 
frontend hasta el backend, funcione como se espera.

En este proyecto, para las pruebas E2E del backend, se utiliza Karate, un marco de trabajo para pruebas de API que 
permite crear scripts de pruebas de manera sencilla y eficiente. Karate proporciona una sintaxis legible y fácil de usar,
lo que facilita la escritura y comprensión de las pruebas.

El código fuente para estas pruebas se encuentra en el repositorio [**Risk-App-Test**](https://github.com/Meli-Risks/Risk-App-Test).
Este repositorio contiene todos los scripts de prueba escritos para el proyecto, organizados y listos para ser ejecutados.

Test summary:

![Tests summary](https://files-manager-jp.s3.us-east-2.amazonaws.com/test.summary.png)

Karate summary:

![Tests](https://files-manager-jp.s3.us-east-2.amazonaws.com/karate-tests.png)

---

## 7. Diagrama Entidad Relación

![Diagrama Entidad Relación](https://files-manager-jp.s3.us-east-2.amazonaws.com/mer.png)