Para crear formularios, haga click en el botón **Nuevo**, este habilitará un espacio al final del listado de formularios, en el cual debe diligenciar los campos de **Nombre**, **Etiqueta**, **Notificar A**, **Mensaje De** y **Asunto**. Seguido haga click en el botón de **Guardar**.

![image](https://user-images.githubusercontent.com/58488533/96633537-db868d00-12de-11eb-9b0c-cc88576274f6.png)

Una vez haya creado el formulario, haga click en el botón de **Editar**, para configurar y crear los campos del formulario.

![image](https://user-images.githubusercontent.com/58488533/96634609-62883500-12e0-11eb-8a43-860db1190e74.png)

Puede configurar los parámetros del formulario (Etiqueta, Asunto, Notificar A, Mensaje De, Máxima Cantidad de Respuestas, Fecha Cierre, Permitir edición de respuestas, Edición de respuestas hasta, Requiere Invitación, Descripción, Mensaje Agradecimiento, Mensaje De Invitación, entre otros).

![image](https://user-images.githubusercontent.com/58488533/96635996-3ec5ee80-12e2-11eb-83e3-64039b69b362.png)

Para crear los campos del formulario, haga click en **Campos**, seguido haga click en el botón de *Agregar*, se habilitará una fila en la cual podrá colocar la información del campo.

![image](https://user-images.githubusercontent.com/58488533/96636475-f3f8a680-12e2-11eb-9e78-9588abb78346.png)

![image](https://user-images.githubusercontent.com/58488533/96636370-d592ab00-12e2-11eb-9741-a6c897aad651.png)

Diligencie los campos del formulario, teniendo en cuenta:
- **Nombre** -el nombre inicia en mayúscula. Si es una palabra compuesta por dos o mas palabras, se escriben sin espacio y cada palara inicia en mayúscula. Ejemplo: CampoUno-.
- **Etiqueta**.
- **Descripción** *(opcional)*.
- **Tipo** 
  - text y textarea (campos de texto)
  - email
  - number
  - file (archivos)
  - section (títulos)
  - date (fecha)
  - checkbox y select (campos de selección)
  - firma
  - hidden (campos ocultos)-
- **Visible** -true para Si, false para No, para usar visible condicional utilice expresiones: **getValor("Campo") == "Valor"**-
- **Requerido** -true para Si, false para No-
- **Opciones** (Si los campos son tipo checkbox o select, deberá indicar las opciones de selección, escríbalas separadas por ";". Ejemplo: Opción 1;Opción 2;Opción 3)
- **Orden** -el orden en que estarán los campos en el formulario-

![image](https://user-images.githubusercontent.com/58488533/96728263-8cda0100-1379-11eb-9d83-8c467955739c.png)

Haga click en **Guardar**, para guardar los cambios realizados en el formulario.
