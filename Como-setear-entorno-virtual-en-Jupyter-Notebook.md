# USO DE JUPYTER NOTEBOOK EN UN ENTORNO VIRTUAL

En este artículo, veremos cómo configurar el entorno virtual en Jupyter. A veces queremos usar el cuaderno Jupyter en un entorno virtual para que solo los paquetes seleccionados estén disponibles en el alcance del cuaderno. Para hacer esto, tenemos que agregar un nuevo kernel para el entorno virtual en la lista de kernels disponibles para el cuaderno Jupyter. Veamos cómo hacer eso:

## Paso 1: crear un entorno virtual

Abra el directorio donde desea crear su proyecto. abra cmd / powershell y navegue hasta el mismo directorio y ejecute los siguientes comandos para crear un entorno virtual.

<code>python -m venv venv</code>

![image](https://user-images.githubusercontent.com/76167482/201991723-54934cd1-dbaf-43d8-9feb-6f09227e0684.png)

## Paso 2: activar el entorno virtual

Ahora que tenemos nuestro entorno virtual activémoslo.

<code>venv\Scripts\activate</code>

![image](https://user-images.githubusercontent.com/76167482/201992086-3cf9d2c4-d89c-4aed-a494-4c2ed3ac4cde.png)

## Paso 3: Instale el kernel de jupyter para el entorno virtual usando el siguiente comando:

La ejecución del siguiente comando creará un kernel que se puede utilizar para ejecutar los comandos del cuaderno de jupyter dentro del entorno virtual.

<code>ipython kernel install --user --name=venv</code>

![image](https://user-images.githubusercontent.com/76167482/201992385-85919e08-0a1b-4550-8262-5be4176fc896.png)

## Paso 4: seleccione el kernel instalado cuando desee utilizar jupyter notebook en este entorno virtual

Veamos ahora si nuestro kernel está creado. Simplemente ejecute el comando "jupyter notebook" en el símbolo del sistema o en Powershell y se abrirá el entorno de jupyter. Haga clic en el kernel y haga clic en cambiar kernel, podrá ver el kernel que acaba de crear.

![image](https://user-images.githubusercontent.com/76167482/201992524-9419dd66-1ba3-4851-9954-fede4195827a.png)

Puede ver que ahora tiene el kernel en la lista de kernels y ahora puede tener dependencias separadas para el cuaderno jupyter y estar más organizado. 

## Desinstalar el kernel

Una vez que haya terminado con el proyecto y ya no necesite el kernel, puede desinstalarlo ejecutando el siguiente código:

<code>jupyter-kernelspec uninstall venv</code>

![image](https://user-images.githubusercontent.com/76167482/201992778-2505fade-9afc-46c4-a6df-2fc23730383c.png)

