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
