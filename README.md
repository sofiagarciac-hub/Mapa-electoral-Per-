# 🗺️ Mapa Electoral del Perú por Provincias

![Mapa Electoral](02_outputs/mapa_partido_ganador_provincias.png)

> Tutorial paso a paso para crear un mapa coroplético del Perú a nivel provincial
> coloreado según el partido ganador, usando R y ggplot2.
> 
Al seguir este tutorial podrás:

- Leer y manipular archivos geoespaciales (shapefiles) en R
- Unir datos electorales con un mapa usando ubigeos
- Crear un mapa temático con colores por partido político
- Exportar el mapa en alta resolución (PNG 300 DPI)

## Requisitos previos

### Programas necesarios
| Programa | Versión recomendada | Descarga |
|----------|-------------------|---------|
| R        | 4.0 o superior    | [cran.r-project.org](https://cran.r-project.org) |
| RStudio  | Cualquier versión reciente | [posit.co/download/rstudio](https://posit.co/download/rstudio-desktop/) |

### ¿Primera vez usando R?
No te preocupes. Solo necesitas saber ejecutar líneas de código.
En RStudio selecciona el código y presiona **Ctrl + Enter** (Windows)
o **Cmd + Enter** (Mac).

---

## Paso 1 — Instalar los paquetes

Abre RStudio y ejecuta esto **una sola vez**:
```r
install.packages(c("sf", "tidyverse", "ggplot2", "readxl", "stringr"))
```
### ¿Para qué sirve cada paquete?
| Paquete     | Función |
|---------    |---------|
| `sf`        | Leer y procesar archivos geoespaciales (shapefiles) |
| `tidyverse` | Manipular y limpiar datos |
| `ggplot2`   | Crear gráficos y mapas |
| `readxl`    | Leer archivos Excel (.xlsx) |
| `stringr`   | Manipular texto (limpiar ubigeos) |

---

## Paso 2 — Descargar los archivos necesarios

### 2.1 Shapefile provincial del Perú
1. Entra a [GEO GPS PERÚ](https://www.geogpsperu.com)
2. Busca **"límite provincial"**
3. Descarga el archivo comprimido (.zip)
4. Extrae todos los archivos en una carpeta

> **Importante:** El shapefile viene con varios archivos
> (.shp, .dbf, .shx, .prj, etc.). Deben estar **todos en la misma carpeta**
> para que funcione correctamente
> 

<img width="1419" height="619" alt="image" src="https://github.com/user-attachments/assets/269ef83d-3c74-4c79-b48f-0269e136a4de" />
<img width="817" height="268" alt="image" src="https://github.com/user-attachments/assets/baefc77d-7968-4c91-a52a-228e9a52f162" />


### 2.2 Base de datos electoral
Descarga la plantilla Excel con los resultados por provincia.
Debe tener al menos estas dos columnas "Ubigeo" "Partido ganador":

| ubigeo | ganador |
|--------|---------|
| 0101   | FUERZA POPULAR |
| 0102   | JUNTOS POR EL PERÚ |
| ...    | ... |

> El **ubigeo** es el código numérico que identifica cada provincia.
> Puedes encontrarlo en los datos oficiales de la ONPE o el INEI. 

---

## Paso 3 — Organizar tus archivos
Crea esta estructura de carpetas en tu computadora:
mapa-electoral-peru/
├── 01_inputs/
│   ├── shapefiles/
│   │   ├── Provincial.shp
│   │   ├── Provincial.dbf
│   │   ├── Provincial.shx
│   │   └── Provincial.prj
│   └── datasets/
│       └── resultados_electorales.xlsx
├── 02_outputs/        ← aquí se guardará el mapa
└── mapa_electoral.R

---

## Paso 4 — El código completo

Crea un archivo `mapa_electoral.R` y pega el siguiente código, puedes realizar las modificaciones que creas necesarias:

```r
# ============================================================
# MAPA ELECTORAL DEL PERÚ POR PROVINCIAS
# Autor: [tu nombre]
# Fecha: 2025
# Fuente shapefile: GEO GPS PERÚ
# Fuente datos: ONPE
# ============================================================

# ── Cargar paquetes ──────────────────────────────────────────
library(sf)
library(tidyverse)
library(ggplot2)
library(readxl)
library(stringr)

# ── Carpetas ─────────────────────────────────────────────────
# CAMBIA esta ruta por la carpeta donde guardaste los archivos
wd <- list()
wd$root    <- "C:/Users/TU_USUARIO/Documents/mapa-electoral-peru/"
wd$outputs <- paste0(wd$root, "02_outputs/")

# ── Leer archivos ────────────────────────────────────────────
# Se abrirá una ventana para seleccionar el archivo .shp
archivo_shp   <- file.choose()
mapa_prov     <- st_read(archivo_shp)

# Se abrirá una ventana para seleccionar el archivo .xlsx
archivo_excel <- file.choose()
resultados    <- read_excel(archivo_excel)

# ── Diagnóstico ──────────────────────────────────────────────
cat("Columnas shapefile:\n"); print(names(mapa_prov))
cat("Columnas Excel:\n");     print(names(resultados))

# ── Detectar columna ubigeo automáticamente ──────────────────
posibles <- c("UBIGEO","IDPROV","COD_PROV","CODPROV",
              "UBIGEO_PROV","ubigeo","CODIGO","codigo")
col_shp  <- posibles[posibles %in% names(mapa_prov)][1]
if (is.na(col_shp)) stop("No encontré columna ubigeo. Revisa names(mapa_prov)")
cat(paste("Columna ubigeo detectada:", col_shp, "\n"))

# ── Detectar ancho del ubigeo (4 o 6 dígitos) ────────────────
ancho <- max(nchar(trimws(as.character(mapa_prov[[col_shp]]))), na.rm = TRUE)
cat(paste("Ancho ubigeo:", ancho, "dígitos\n"))

# ── Normalizar ubigeos ───────────────────────────────────────
mapa_prov <- mapa_prov %>%
  mutate(ubigeo = str_pad(as.character(.data[[col_shp]]),
                          width = ancho, side = "left", pad = "0"))

resultados <- resultados %>%
  mutate(
    ubigeo  = str_pad(as.character(ubigeo),
                      width = ancho, side = "left", pad = "0"),
    ganador = str_to_upper(str_trim(ganador))
  )

# ── Verificar match ──────────────────────────────────────────
n_match <- sum(mapa_prov$ubigeo %in% resultados$ubigeo)
cat(paste("Provincias con match:", n_match, "de", nrow(mapa_prov), "\n"))
if (n_match == 0) {
  cat("Ejemplos shapefile:\n"); print(head(mapa_prov$ubigeo))
  cat("Ejemplos Excel:\n");     print(head(resultados$ubigeo))
  stop("Ningún ubigeo coincide. Revisa los ejemplos de arriba.")
}

# ── Unir shapefile con resultados ────────────────────────────
mapa_final <- mapa_prov %>%
  left_join(resultados, by = "ubigeo")

# ── Colores por partido ──────────────────────────────────────
colores_partidos <- c(
  "JUNTOS POR EL PERÚ"                   = "#2ecc71",
  "FUERZA POPULAR"                       = "#e67e22",
  "OBRAS"                                = "#95a5a6",
  "PARTIDO DEL BUEN GOBIERNO"            = "#f1c40f",
  "AHORA NACIÓN"                         = "#e74c3c",
  "PARTIDO POLÍTICO COOPERACIÓN POPULAR" = "#ecf0f1",
  "RENOVACIÓN POPULAR"                   = "#3498db"
)

# Partidos sin color → gris automático
extras <- setdiff(unique(na.omit(mapa_final$ganador)), names(colores_partidos))
if (length(extras) > 0) {
  cat("Partidos sin color asignado (→ gris):\n"); print(extras)
  colores_partidos <- c(colores_partidos,
                        setNames(rep("#bdc3c7", length(extras)), extras))
}

# ── Crear mapa ───────────────────────────────────────────────
mapa <- ggplot(mapa_final) +
  geom_sf(aes(fill = ganador),
          color     = "black",
          linewidth = 0.08) +
  scale_fill_manual(
    values   = colores_partidos,
    na.value = "grey90",
    name     = "Partido ganador"
  ) +
  coord_sf(datum = st_crs(mapa_final)) +
  labs(
    title    = "Partido ganador por provincia",
    subtitle = "Elecciones — Perú",
    caption  = "Fuente: ONPE. Elaboración propia"
  ) +
  theme_bw() +
  theme(
    plot.title          = element_text(size = 18, face = "bold",
                                       hjust = 0.5, margin = margin(b = 4)),
    plot.title.position = "plot",
    plot.subtitle       = element_text(size = 13, hjust = 0.5,
                                       color = "grey40",
                                       margin = margin(b = 10)),
    plot.caption        = element_text(size = 9, color = "grey50", hjust = 0.5),
    legend.title        = element_text(size = 11, face = "bold"),
    legend.text         = element_text(size = 9),
    legend.position     = "right",
    legend.key.size     = unit(0.5, "cm"),
    axis.title          = element_blank(),
    axis.text           = element_blank(),
    axis.ticks          = element_blank(),
    panel.grid          = element_blank(),
    panel.border        = element_blank(),
    plot.background     = element_rect(fill = "white", color = NA),
    plot.margin         = margin(15, 15, 10, 15)
  )

# ── Mostrar y guardar ────────────────────────────────────────
print(mapa)

ggsave(
  filename = paste0(wd$outputs, "mapa_partido_ganador_provincias.png"),
  plot     = mapa,
  width    = 10,
  height   = 12,
  dpi      = 300,
  bg       = "white"
)
cat("✅ Mapa guardado en:", wd$outputs, "\n")
```

---

## Paso 5 — Ejecutar el código
1. Abre `mapa_electoral.R` en RStudio
2. Selecciona todo el código con **Ctrl + A**
3. Ejecuta con **Ctrl + Enter**
4. Cuando aparezca la ventana de selección de archivos:
   - Primera ventana → selecciona el archivo `.shp`
   - Segunda ventana → selecciona el archivo `.xlsx`
## Resultado esperado

El mapa final mostrará las 196 provincias del Perú coloreadas
según el partido ganador en cada una.

<img width="3000" height="3600" alt="mapa_partido_ganador_provincias" src="https://github.com/user-attachments/assets/b1c22880-607e-41b3-9f44-aa3d0a218a5f" />


## 📚 Referencias

- [GEO GPS PERÚ](https://www.geogpsperu.com) — shapefiles del Perú
- [ONPE](https://www.onpe.gob.pe) — resultados electorales oficiales
- [Tutorial de referencia](https://github.com/rmcondor/rmaps-peruvian-case) — rmcondor
- [Documentación sf](https://r-spatial.github.io/sf/)
- [Documentación ggplot2](https://ggplot2.tidyverse.org)   
