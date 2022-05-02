## Estructura de directorios
* include: SQL Files

Ejemplo: 
SQL_Universidad_Tecnologica_Nacional.sql

* dags: DAGs

Ejemplo:
DAG_Universidad_Tecnologica_Nacional.py

* files: Archivos .csv obtenidos al realizar la consulta 

Ejemplo: universidad_tecnologica_nacional.csv

* datasets: Contiene los .txt luego de normalizar los datos con pandas

Ejemplo: universidad_tecnologica_nacional.txt

* assets: Contiene el archivo de códigos postales/localidades

Resumen:
```
|--include
|  |----SQL_Universidad_Tecnologica_Nacional.sql
|--dags
|  |----DAG_Universidad_Tecnologica_Nacional.py
|--files
|  |----universidad_tecnologica_nacional.csv
|--datasets
|  |----universidad_tecnologica_nacional.txt
|--assets
|  |----codigos_postales.csv
```


## Definiciones de Configuración
### Airflow
