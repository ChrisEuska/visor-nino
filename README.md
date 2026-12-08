# Visor del Niño - Análogo 2023-2024

Visor en Streamlit de posibles escenarios de riesgo ante un eventual Fenómeno El Niño, a partir de los reportes de emergencias de junio 2023 a mayo 2024.

## Ejecutar en el computador

    pip install -r requirements.txt
    streamlit run visor_final.py

## Datos

- `data/datos_visor.parquet`: reportes UNGRD, solo las columnas que usa el visor (sin comentarios de texto libre).
- `data/colombia_*.json`: límites de departamentos y municipios.

Realizado por Christian Euscátegui (SCR/UNGRD).
