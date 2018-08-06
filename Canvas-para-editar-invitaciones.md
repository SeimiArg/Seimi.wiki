Canvas para editar invitaciones

Input:
-	Json con atributos.
Output:
-	Json con atributos

Especificaciones:
-	Pueden ser invitaciones veritcales u horizontales, pero siempre del mismo tamaño.
-	Por default, siempre habrá un input “modelo” que el usuario podrá modificar (así la tarjeta no aparece vacía)
-	Debe verificar que estén las fuentes bien cargadas antes de que el usuario pueda editar. Mientras tanto, mostarle un ícono de “cargando”. Para empezar, vamos a ofrecer un max de 10 tipografías.
-	Debe guardar en memoria los cambios del usuario cada x segundos.
-	El usuario debe poder editar cualquier linea de los atributos modelo y agregar/eliminar lineas nuevas.
-	No siempre serán lineas una abajo de otra. Puede haber lineas en 2 o 3 columnas también. (ver imagenes adjuntas).
-	Cuando graba la versión final, debe generarse una imagen apta para impresión, otra de menor resolución para web y además grabar todos los atributos en en una tabla para que pueda volver a editarse.
-	Cada vez que se edita y graba, el nombre de la foto cambia y se va guardando la última versión.
-	El usuario debe poder cambiar: Tipografía, tamaño, interlineado, alineación, espaciado, formato (negrita, italica, subrayado).

![](https://tienda.seimi.com.ar/24-large_default/invitacion-de-casamiento-modelo-vintage.jpg)
![](https://tienda.seimi.com.ar/66-large_default/invitacion-de-casamiento-modelo-dots.jpg)