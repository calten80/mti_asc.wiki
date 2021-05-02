# read_mdf_tracks_v1
Función que recibe un ángulo y un archivo MTrackJ MDF, los datos recibidos son retornados en un Pandas DataFrame. Por cada Point se genera un registro en el DataFrame, incluyendo una columna que indica el correspondiente número de track y el ángulo entregado a la función.

## Dependencias
Librería [pandas](https://pandas.pydata.org/) (Python).

`import pandas as pd`

## Entradas
La función recibe 2 parámetros:
1. parámetro llamado _angle_ de tipo **int**. Ángulo que será incluido en la último columna del DataFrame.
2. parámetro llamado _filename_ de tipo **str**. Corresponde a ruta a archivo MDF

## Salida
La función genera una salida de una instancia de pd.DataFrame ([Pandas DataFrame](https://pandas.pydata.org/docs/reference/frame.html)).

## Ejemplo de uso
`df_tracks = read_mdf_tracks_v1(45, "data.mdf")`

## Código Fuente
Código fuente disponible en Google Colab [read_mdf_tracks_v1](https://colab.research.google.com/drive/1r04QrgdvZWZy_8GfMxBYZjTmN4sbC4_C#scrollTo=-KSxWsXV5cTN)

## Información Relacionada
* [MTrackJ: An ImageJ Plugin for Motion Tracking and Analysis](https://imagescience.org/meijering/software/mtrackj/)
* [MTrackJ Data File Format](https://imagescience.org/meijering/software/mtrackj/format/)