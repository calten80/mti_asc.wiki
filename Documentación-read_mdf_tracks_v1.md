# read_mdf_tracks_v1
Función que recibe un ángulo y un archivo MDF 

## Dependencias
Librería [pandas](https://pandas.pydata.org/) (Python).

`import pandas as pd`

## Entradas
La función recibe 2 parámetros
1. parámetro llamado _angle_ de tipo **int**
2. parámetro llamado _filename_ de tipo **str**

## Salida
La función genera una salida de una instancia de pd.DataFrame ([Pandas DataFrame](https://pandas.pydata.org/docs/reference/frame.html)).

## Ejemplo de uso
`df_tracks = read_mdf_tracks_v1(45, "example.mdf")`

## Código Fuente
Código fuente disponible en Google Colab [read_mdf_tracks_v1](https://colab.research.google.com/drive/1r04QrgdvZWZy_8GfMxBYZjTmN4sbC4_C#scrollTo=-KSxWsXV5cTN)