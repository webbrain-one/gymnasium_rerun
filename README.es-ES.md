

Registra entornos de gymnasium para Aprendizaje por Refuerzo usando Rerun.

![alt text](image.png)

Para este ejemplo, se creó un wrapper que se invoca durante el entrenamiento con stable-baselines3. Entrenar durante un gran número de pasos puede generar archivos `.rdd` de tamaño superior a la memoria RAM, por lo que se incluyen las siguientes opciones en el wrapper:
- `filename` - Guarda los datos registrados en el archivo especificado.
- `skip_episodes` - Omite el número indicado de episodios para mantener el archivo `.rdd` más pequeño.
- `viewer` - Es posible elegir entre `script` o `notebook` dependiendo de cómo se ejecute el código de entrenamiento.

## Ejecutar el código
Para ejecutar este ejemplo, puedes instalarlo con `uv`:
```shell
pip install uv
git clone https://github.com/ag-mout/gymnasium_rerun
cd gymnasium_rerun
uv sync
```
En la carpeta encontrarás dos ejemplos:
- `main.py` - Ejecuta 5 episodios de 500 pasos aleatorios, omitiendo 3 a la vez, los cuales se registran en el visor nativo (llamado mediante `rr.spawn()`).
- `training_example.ipynb` - Entrena un modelo seguidor de línea basado en <https://github.com/ag-mout/gym-line-follower>, y guarda una ejecución de prueba en un archivo `.rrd` para ser abierto en el visor nativo una vez completado.

El notebook también puede ejecutarse en Google Colab en: https://colab.research.google.com/drive/1XEizcsiQgTHrAEZYWNfV-Hnv_kbnqNr9?usp=sharing

## Preguntas Frecuentes

### Puedo omitir episodios, pero ¿qué pasa si solo quiero mantener los más recientes?
He intentado usar `Clear` para eliminar datos antiguos, y también he probado con las opciones de registros `static` y `disable_timeline`. Siempre resultaba en un archivo excesivamente grande, por lo que opté por omitir episodios para mantener el archivo más pequeño. Los planes futuros incluyen almacenar solo los episodios más recientes, o dividir la grabación en varios archivos si el espacio en disco no es un problema para el usuario. De esta manera, la limitación para la visualización será la RAM disponible, ya que Rerun carga el archivo completo en la RAM (con planes en el SDK para habilitar la visualización de archivos más grandes que la memoria).

### ¿Dónde puedo encontrar el entorno original para el aprendizaje por refuerzo?
El entorno original es de nplan y está aquí: https://github.com/nplan/gym-line-follower  
Sin embargo, no funciona con la versión más reciente de `gymnasium`. El fork de khleedavid corrige algunos de los problemas aquí: https://github.com/khleedavid/gym-line-follower  
Luego, actualicé el código debido a problemas de compatibilidad con versiones más recientes de `matplotlib`, y agregué `uv` para facilitar la instalación del mismo entorno de Python a cualquier persona (y para que a mí me sea más fácil ejecutarlo tanto localmente como en Google Colab). También incluye algunos ajustes en el espacio de acciones y las recompensas para incentivar a que vaya más rápido: https://github.com/ag-mout/gym-line-follower

### ¿Por qué el ejemplo tarda tanto en ejecutarse?
El ejemplo requerirá aproximadamente 1-2 horas en Google Colab hasta estar completamente entrenado para lograr una finalización rápida de la pista.  
La razón por la que se eligió este ejemplo es simple: el primer robot que programé, hace 15 años, fue un seguidor de línea para un proyecto escolar. Llegó al final de la pista con un algoritmo muy sencillo, pero era muy lento. Así que opté por aplicar aprendizaje por refuerzo en un seguidor de línea para cerrar el círculo con ese viejo proyecto y lograr una finalización de la pista mucho más rápida.
