# Ejecución

Se ha creado un archivo aparte ´fire.py´ que será llamado por los archivos “wildfire_QLearning_MP.py” y “multiple_wildfire_QLearning_MP.py”. Este archivo contiene el modelo del fuego y como se produce, se propaga y se extingue un incendio. Estos datos que podemos consultar para saber si una zona está incendiada, son utilizados para modificar la recompensa y así premiar la vigilancia de puntos de interés incendiados.

*Insertar capturas de matrices*

Al ejecutar el código de cualquiera de estos archivos, se ejecutará de manera paralela (en otro procesador) el código correspondiente al funcionamiento y entrenamiento del modelo del drone y el código correspondiente al inicio del incendio. 



# Funcionamiento

Para la implementación del modelo de fuego en nuestro problema se tuvo que rasterizar el mapa según los números de puntos especificados, de tal manera que se genera una matriz de ⌈dimensión número de puntos * 3 ⌉. Se realiza de tal manera para poder separar los puntos de interés con puntos de relleno, posteriormente llamados HuecoX, para una más realista y más lenta propagación del fuego. Las coordenadas de esta matriz, determinan la posición real en coordenadas GPS, quedando así la matriz de propagación de fuegos equivalente a las localizaciones de la zona. 

*Insertar captura del primer mapeado del mapa con 5 puntos y de QGroundControl con los puntos si se puede sacar la captura fachera*

Cuando comienza el problema o una nueva época, se parte de una situación inicial donde no existe ningún incendio y donde el drone simplemente vigilará los distintos puntos según su entrenamiento. Cada 60 segundos, con una probabilidad descrita en la variable `wildfire_probability` empezará un incendio en un punto aleatorio y este tendrá otra cierta probabilidad de propagarse a las casillas adyacentes, ‘wildfire_propagation’. 


De manera paralela, las zonas con incendio tienen una probabilidad de extinguirse, ‘wildfire_extinguished’ , permitiendo equilibrar el mapa de incendios. En el caso de que se extinga por completo un incendio, se volverá al punto inicial del problema y se provocará un nuevo incendio según el valor `wildfire_probability`.


