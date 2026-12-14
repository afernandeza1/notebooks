# Notebooks meteorológicos

Este repositorio reúne dos cuadernos de análisis y los datos auxiliares disponibles en `Datos/`. Las rutas de los cuadernos son relativas a la raíz del proyecto.

## Instalación

Instala Miniforge o Miniconda y crea el entorno desde esta carpeta:

```powershell
conda env create -f environment.yml
conda activate notebooks-aemet
jupyter lab
```

Abre el notebook desde JupyterLab. Para que las rutas `Datos/...` funcionen, inicia JupyterLab en la raíz del repositorio.

## Cuadernos

- `visualizar-PGW.ipynb` lee los CSV de estadísticas guardados en `Datos/` y genera histogramas y mapas. Cartopy puede descargar datos geográficos de Natural Earth la primera vez que se dibujan las costas.
- `Alicante2610_AIFS_ensv2_precipitacion.ipynb` remapea la precipitación GRIB a la rejilla NetCDF AIB_2.5 y genera mapas y estadísticas. Requiere la plantilla `Datos/Mask/lsm_clim_AIB_2.5_h46_aro_VAL2410_aifsv2_m0024_base_aib_m2d_fx.nc` y los GRIB de miembros indicados por `GRIB_PATTERN` en la celda de configuración. El directorio local contiene solo el miembro 0001; para procesar el ensemble completo hacen falta los miembros 0001–0100. El GRIB de 595 MB y la caché `.npy` generada no se incluyen en Git y aparecen en `.gitignore`.

## Datos incluidos

`Datos/` contiene estadísticas CSV, mapas PNG, rejillas NetCDF y muestras GRIB de AIFS, IFS, ERA5T y HCLIM que estaban disponibles en el entorno al preparar este repositorio. Los archivos grandes generados durante el cálculo se mantienen fuera del control de versiones.

El notebook de Alicante guarda las salidas y la caché bajo `figuras/`. El notebook de visualización usa los CSV ya incluidos, por lo que puede ejecutarse sin descargar los GRIB del ensemble.
