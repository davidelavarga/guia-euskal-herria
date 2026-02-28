# Euskal Herria — Guía de viaje

Sitio web complementario a la guía de viajes en papel sobre Euskal Herria. Servido con GitHub Pages (HTML estático, sin frameworks).

## Estructura

```
/
├── index.html                 ← Landing con las 7 provincias
├── CNAME                      ← Dominio personalizado (vacío hasta configurar)
├── styles/
│   └── main.css               ← Estilos compartidos
├── araba/index.html
├── bizkaia/index.html
├── gipuzkoa/index.html
├── nafarroa/index.html
├── lapurdi/index.html
├── nafarroa-beherea/index.html
└── zuberoa/index.html
```

## Añadir una nueva subpágina (localidad)

1. Crear un directorio dentro de la provincia correspondiente:

```bash
mkdir -p gipuzkoa/donostia
```

2. Copiar la plantilla de una página de provincia y adaptarla:

```bash
cp gipuzkoa/index.html gipuzkoa/donostia/index.html
```

3. En el nuevo `index.html`:
   - Cambiar el título y encabezado.
   - Ajustar la ruta del CSS a `../../styles/main.css`.
   - Mantener la misma clase de body (`provincia-gipuzkoa`).
   - Actualizar el enlace de vuelta para apuntar a `../` (la provincia).

4. Añadir un enlace a la nueva subpágina en la sección "Localidades" de la página de provincia.

## Configurar dominio personalizado

1. Escribir el dominio en el fichero `CNAME` (una sola línea, sin protocolo):

```
tudominio.eus
```

2. En el proveedor DNS, crear un registro CNAME que apunte a `<usuario>.github.io`.

3. En GitHub → Settings → Pages, verificar que el dominio personalizado está activo.

## Desarrollo local

Abrir con cualquier servidor estático:

```bash
python3 -m http.server 8000
# o
npx serve .
```

## Provincias y colores

| Provincia | Color |
|---|---|
| Araba | `#2E7D32` |
| Bizkaia | `#C62828` |
| Gipuzkoa | `#1565C0` |
| Nafarroa | `#E8A817` |
| Lapurdi | `#6A1B9A` |
| Nafarroa Beherea | `#00838F` |
| Zuberoa | `#E65100` |
