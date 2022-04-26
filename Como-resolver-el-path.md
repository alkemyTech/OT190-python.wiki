import pathlib
path_p = (pathlib.Path(__file__).parent.absolute()).parent
....
## En la definicion del DAG
...
template_searchpath=f'{path_p}/airflow/include',
### aqui les dejo la documentación:
https://docs.python.org/3/library/pathlib.html