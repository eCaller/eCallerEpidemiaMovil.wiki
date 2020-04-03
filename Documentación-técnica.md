## Indice

1. [Descripción general](documentación-técnica#descripción-general)
2. [Licencia](documentación-técnica#licencia)
3. [Arquitectura de la solución](documentación-técnica#arquitectura-de-la-solución)
4. [App móvil](documentación-técnica#app-móvil)
5. [Aplicación web](documentación-técnica#aplicación-web)
6. [Infraestructura para el despliegue](documentación-técnica#infraestructura-para-el-despliegue)

## Descripción general

El software desarrollado por Ingenia (en adelante, eCaller Epidemias) se concibe desde su nacimiento como un proyecto de software libre, con el objetivo de poner en manos de la comunidad una herramienta que posibilite a los organismos de salud de cada país desplegar una solución que, por un lado, ayude a descongestionar los centros de atención de emergencias de llamadas y, por otro, facilite el seguimiento de los pacientes con COVID-19 de forma ágil y rápida.

## Licencia

eCaller Epidemias se ha desarrolado bajo la licencia GNU GPL v3.0 (https://www.gnu.org/licenses/gpl-3.0.html) para que todos aquellos organismos que deseen, puedan adaptarlo a sus necesidades.

## Arquitectura de la solución

La arquitectura de alto nivel de la solución software, así como las tecnologías seleccionadas para su implementación, se pueden visualizar en la siguiente imagen:

## App móvil

La app móvil estará disponible en Google Play.
Ha sido diseñada para Android y en su diseño e implementación se han utilizado las siguientes tecnologías:
* **`Front-End`**:
- Webview.
- Vue.js.
* **`Front-End`**:
- Back-End: API Rest para la comunicación con el servidor.
* **`Componentes de servidor`**:
- Node.js.
- Ngink.
- Postresql. 

## Aplicación web



## Infraestructura para el despliegue




Cualquier usuario vinculado con la organización sanitaria podrá hacer uso de la app móvil para conocer si es o no un potencial portador de la enfermedad. Para ello, el usuario sólo tendrá que descargar, instalar y hacer uso de la app móvil en su dispositivo.

El diseño de los formularios adopta un estilo minimalista con objeto de que el tiempo de uso de la aplicación se reduzca a escasos minutos.

![inicio](https://github.com/eCaller/eCallerEpidemiaMovil/blob/master/docs/img/inicio.png)
![seleccion](https://github.com/eCaller/eCallerEpidemiaMovil/blob/master/docs/img/seleccion.png)