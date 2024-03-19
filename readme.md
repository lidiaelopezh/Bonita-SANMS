# PROYECTO: BONITASANMS
Proyecto de adaptación de los diversos procesos existentes en la empresa SANMS Servicios de Ingeniería S.A.C.

## Instalación
Tener instalado el programa BonitaStudio version 2022.1.0 binario 
```
BonitaStudioCommunity-2022.1-u0.zip
```
Clonar el proyecto 
```
git clone https://github.com/sanms-development/BonitaSanms.git
```
Cambiar la branch correspondiente al proceso que se va a implementar.
```
git checkout <nombre_proceso>
```

##  Ambientes de Trabajo
Existen tres Ambientes de Trabajo:
- Produccion
- Aseguramiento de la calidad (QA)
- Desarrollo 

## Flujo de Trabajo 
Existen tres ramas importantes
- Master 
- Development
- Branch de Proyecto

Pasos importantes a seguir:

1. Todos los _**branch de Proyecto**_ se originan a partir de _**Development**_
2. El **Área de Desarrollo** trabajara sobre un _**branch de Proyecto**_
3. Al realizar una entrega al **Área de QA**, el **Área de Desarrollo** debe indicar el commit específico del _**branch del Proyecto**_ correspondiente a la entrega.
4. Al certificar el proyecto, el **Área de QA** valida el _**branch de Proyecto**_ en cuestión.
5. Obtenida la validación, el **Área de Desarrollo** debe realizar un merge del _**branch de Proyecto**_ hacia el branch _**Development**_.
6. Una vez que el **Área de Producción** confirma que la instalación se ha realizado correctamente, el **Área de Desarrollo** debe proceder a hacer un merge de _**Development**_ hacia _**Master**_.
7. El _**branch del proyecto**_ será eventualmente eliminado tras un periodo de tiempo prudente.
8. Para realizar cambios adicionales, se debe crear un nuevo _**branch del proyecto**_ a partir de _**Development**_, reiniciando así el flujo de trabajo.


## ARQUITECTURA DE UN PROCESO EN BONITASOFT
![](./img/Arquitectura_BonitaSanms.jpg)

Todas los procesos implementados en BonitaSoft usan esta arquitectura.
1. **BonitaSoft**: Plataforma de gestión de procesos (BPM) que usa Java y Spring, con diseño gráfico de procesos, generación de código Java, y basada en Apache Tomcat para personalización y gestión avanzada.
2. **Proceso a Implementar**: Metodología estructurada para ejecutar procesos en secuencias de pasos, mejorando la eficacia con la ayuda de BonitaSoft para una gestión ágil.
3. **Notificar Usuario**: Subproceso para informar a usuarios sobre eventos importantes mediante un sistema de notificaciones, asegurando comunicación efectiva en el flujo de trabajo.
4. **PostgreSQL**: Sistema de base de datos relacional de código abierto, robusto y conforme a ANSI SQL, que integrado con BonitaSoft, potencia el desarrollo de soluciones empresariales.
5. **Alfresco**: Plataforma de gestión de contenidos empresariales (ECM) basada en Java, Spring y PostgreSQL, que en combinación con BonitaSoft, facilita la colaboración y gestión de procesos.
6. **SMTP Host**: Servidor para el envío de correos electrónicos que, integrado con BonitaSoft, automatiza notificaciones, mejorando la comunicación y eficacia operativa en empresas.
