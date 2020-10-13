Esta semana la capacitación fue sobre visión 3D, partiendo desde el sistema de coordenadas, las matrices de traslación y rotación, y el funcionamiento de las cámaras que nos llevó a obtener una relación entre el tamaño en pixeles del objeto _p_, la distancia focal _f_ que depende de cada cámara, el tamaño real del objeto _dr_ y la distancia real al objeto _Dr_: **_p/f = dr/Dr_**.

Con la relación mencionada pudimos resolver la misión de la semana que consistió en implementar un detector de patitos que
calcule la posición en 3D y un freno de seguridad si la distancia al pato es muy pequeña. El tamaño del pato y de la detección en pixeles son conocidos, así que debíamos medir la distancia al pato para obtener una constante _C = f*dr_.

Al principio me costó mucho pasar de lo teórico de la capacitación a programar el código. No entendí bien cómo calcular C y la distancia aproximada, así que volví a ver la capacitación que ayudó un poco para entender lo que debería lograr pero aún así seguía necesitando ayuda. Así, a último minuto y con mucha ayuda del equipo docente, logré entender cómo encontrar las variables que estaba buscando y que necesitaba para poder implementar el freno de manera correcta. Finalmente, después de definir el momento en que se active la alerta y lo que debía ocurrir cuando se activara, tanto el detector como el freno funcionaron y así completé la misión de esta semana. 

Aprendí mucho sobre la teoría de la visión 3D e implementándolo en un ejercicio práctico, también entendí cómo funcionaba el código, y cómo con prueba y error, y haciendo correr el código de a poco, ir encontrando y calculando las distintas variables necesarias para completar el desafío. 

