#  Investigación y Reflexión sobre Git, GitHub y Open Source


---

##  Investigación sobre Fork

### ¿Qué es un fork?

Un **fork** es una copia completa de un repositorio de GitHub que se crea en tu propia cuenta. Esta copia incluye todo el historial de commits, ramas, tags y archivos del proyecto original. El fork mantiene una conexión con el repositorio original, lo que permite sincronizar cambios y contribuir mediante Pull Requests.
Es como sacar una fotocopia  para trabajar sobre ella, pero manteniene una referencia al lugar original para poder comparar versiones o devolver tus correcciones.
---

### ¿Para qué se utiliza en GitHub?

El fork en GitHub se utiliza principalmente como una forma de trabajar con proyectos sin afectar el repositorio original. Es especialmente útil para contribuir a proyectos open source, ya que permite experimentar con el código de manera segura y luego proponer mejoras mediante pull requests. También sirve para crear versiones personalizadas de un proyecto, adaptándolo a necesidades específicas o manteniendo una versión modificada de una herramienta. Además, muchas personas lo usan como forma de aprendizaje, ya que permite estudiar código y hacer cambios sin riesgos. Por otro lado, un fork puede funcionar como una forma de preservar proyectos, manteniendo una copia en caso de que el original deje de estar disponible o quede abandonado.


### ¿Qué implicancias tiene trabajar sobre un fork?

Trabajar sobre un fork tiene varias implicancias. Desde el punto de vista técnico, ofrece autonomía total, ya que se puede modificar el código libremente sin necesidad de permisos especiales. Sin embargo, también implica la responsabilidad de mantener el fork actualizado, ya que los cambios del repositorio original no se incorporan automáticamente. Con el tiempo, esto puede generar una divergencia importante entre ambos proyectos. En cuanto a lo legal, es necesario respetar la licencia del proyecto original, lo que generalmente implica mantener la atribución al autor y cumplir con ciertas condiciones; en algunos casos, como con licencias más restrictivas, también puede ser obligatorio mantener la misma licencia. Desde el aspecto colaborativo, un fork es público y forma parte del ecosistema del proyecto, lo que permite tanto recibir contribuciones como enviar mejoras al repositorio original, integrándose así en su comunidad.


### ¿Qué diferencia hay entre fork y clone?

 Un fork es una copia de un repositorio que se crea en la nube, dentro de la cuenta de GitHub del usuario, y mantiene una conexión explícita con el repositorio original. En cambio, un clone es una copia local en la computadora del usuario, que sirve para trabajar directamente con los archivos. El fork tiene un propósito más orientado a la colaboración y publicación, mientras que el clone se centra en el trabajo local. Además, para hacer un fork se necesita una cuenta de GitHub, mientras que clonar un repositorio público no lo requiere. En términos de flujo de trabajo, lo habitual es primero hacer un fork del proyecto, luego clonar ese fork en la computadora, trabajar localmente, subir los cambios al fork y finalmente proponerlos al repositorio original mediante un pull request.

---

##  Investigación sobre Licenciamiento

### ¿Qué tipo de licencia es?

El proyecto **GitHub Profile Views Tracker** utiliza la licencia **MIT** (Massachusetts Institute of Technology), una de las licencias open source más permisivas y populares.


### ¿Qué permite hacer?

Permite el uso comercial, lo que significa que cualquier persona puede integrar este código en productos con fines de lucro sin la obligación de liberar su propio código derivado. Además, los usuarios tienen total libertad para modificar el software, crear obras derivadas y distribuirlas de la manera que prefieran, ya sea de forma pública o para uso privado sin necesidad de reportar mejoras al autor original. Incluso permite el sublicenciamiento, otorgando la posibilidad de redistribuir el software bajo términos distintos, incluyendo licencias propietarias.



### ¿Qué restricciones tiene?

La restricción principal es la obligación de incluir el aviso de copyright y el texto original de la licencia en todas las copias o partes sustanciales del software. Es importante destacar que el autor no ofrece garantías, entregando el código "tal cual" y quedando exento de cualquier responsabilidad por daños o problemas derivados de su uso. Finalmente, esta licencia no otorga permisos para utilizar el nombre del creador original con fines promocionales, protegiendo así la identidad del autor frente a versiones modificadas por terceros.

---


##  Reflexión



### ¿Qué rol cumple GitHub en el desarrollo open source?


GitHub cumple un rol central en el desarrollo open source porque funciona como una plataforma que organiza y facilita la colaboración entre desarrolladores de todo el mundo. No es solo un lugar donde se almacena código, sino un entorno donde se puede gestionar el desarrollo completo de un proyecto: control de versiones con Git, seguimiento de problemas, revisión de cambios (pull requests) y coordinación entre personas. Gracias a esto, proyectos grandes pueden mantenerse activos con contribuciones de muchas personas de forma ordenada.


### ¿Por qué crees que se estandarizan estas prácticas? 

Estas prácticas se estandarizan porque resuelven problemas comunes cuando varias personas trabajan en un mismo proyecto. Tener un flujo claro —como usar forks, branches y pull requests— permite evitar conflictos, mantener la calidad del código y hacer más eficiente la colaboración. Además, al estar estandarizadas, cualquier desarrollador puede integrarse más fácilmente a un proyecto nuevo sin tener que aprender un proceso completamente distinto.


###  ¿Crees que es importante la documentación en proyectos colaborativos? 

La documentación es fundamental en proyectos colaborativos porque permite que otras personas entiendan, usen y contribuyan al proyecto sin depender de los creadores originales. Una buena documentación explica qué hace el proyecto, cómo se usa y cómo se puede contribuir. Sin esto, el código puede volverse difícil de mantener y el proyecto pierde sostenibilidad a largo plazo.


---

