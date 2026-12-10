# Rentabilidad, inversión y proyecciones

📄 Original: [Mood Cookies Freshly baked .xlsx](https://drive.google.com/file/d/1AXwFHFwQq5NQ0A9SGSmALih5mrhdQ0Ek/view) (hojas PROFFITABILITY, PROYECCIÓN DE VENTAS, P&L)

> 🔒 Información financiera interna. Mantener este repositorio privado.

## Unit economics por canal

Coste de materia prima por cookie: Morning 0,56 € · Flow 0,62 € · Reset 0,63 € · Sleep 0,53 € (ver [Recetas](../03-producto/recetas-y-costes.md)).

### Web (compra mínima 4 unidades, envío a cargo del cliente)

| | Valor |
|---|---|
| PVP | 5,00 € / cookie · 20 € por 4 |
| Coste total por cookie (MP + packaging 0,38 + caja postal 0,40) | ~1,31–1,41 € |

### Cafetería (B2B)

| Cookie | MP | Tarjeta | Coste total | PVP B2B | Beneficio | Obrador (35 %) | Mood (65 %) |
|---|---|---|---|---|---|---|---|
| Morning | 0,56 € | 0,22 € | 0,78 € | 2,80 € | 2,02 € | 0,71 € | 1,31 € |
| Reset | 0,63 € | 0,22 € | 0,85 € | 2,80 € | 1,95 € | 0,68 € | 1,27 € |
| Sleep | 0,53 € | 0,22 € | 0,75 € | 2,80 € | 2,05 € | 0,72 € | 1,33 € |

### Wellness / eventos / corporate

| Cookie | Coste total | PVP B2B | Beneficio | Obrador | Mood |
|---|---|---|---|---|---|
| Morning | 0,94 € | 3,00 € | 2,06 € | 0,72 € | 1,34 € |
| Flow | 1,00 € | 3,00 € | 2,00 € | 0,70 € | 1,30 € |
| Reset | 1,01 € | 3,00 € | 1,99 € | 0,70 € | 1,29 € |
| Sleep | 0,91 € | 3,00 € | 2,09 € | 0,73 € | 1,36 € |

> En otra versión de la hoja, el PVP corporate es 3,50 € e incluye un margen de obrador fijo de 0,95 €. Hay que unificar qué modelo es el vigente: este reparto 65/35 o el coste de producción fijo de 1,25 € de la [propuesta a 0x100](../05-operaciones/colaboracion-0x100-sin-gluten.md).

## Inversión inicial (una vez)

| Concepto | € |
|---|---|
| Registro de marca | 127 |
| Seguro de responsabilidad civil | 200 |
| Registro sanitario | 100 |
| Alta Hacienda (modelo 037) | 0 |
| Máquina termoselladora | 129,99 |
| Cajas de envío interior (75 uds) | 142,49 |
| Cajas de envío postal (90 uds) | 85,49 |
| Laboratorio | 300 |
| Web | 100 |
| **Total** | **1.184,97** |

CAPEX en el P&L: laboratorio 1.200 €, web 2.000 €.

## Costes fijos mensuales

| Concepto | €/mes |
|---|---|
| Contable / asesoría | 50 |
| Google Business | 10 |
| Workspace | 12 |
| Shopify | 50 |
| Cuota de autónomo / SS | 80 (350 en el P&L) |
| Canva | 16 |
| PR / ads / influencers | 300 |

**Punto de equilibrio:** ~2.040 cookies/mes (~68/día). Primer mes: ~1.387 cookies (~46/día).

## Proyección de ventas (año 1)

Tres canales: web (5 €), cafetería (2,80 €), corporate (3,00 €).

| Escenario | Mes 1 | Mes 6 | Mes 12 | **Ventas año 1** | **EBITDA año 1** |
|---|---|---|---|---|---|
| Conservador | 5.520 € | 8.821 € | 16.534 € | **~113.700 €** | **~26.800 €** |
| Realista | 6.393 € | 9.914 € | 17.563 € | **~125.400 €** | **~35.200 €** |
| Optimista | 7.672 € | 11.897 € | 21.076 € | **~150.500 €** | **~44.600 €** |

Desglose del escenario realista por canal (año 1): web ~8.300 € · cafeterías ~50.700 € · corporate ~66.400 €.

### Supuestos del P&L

- Food cost medio: 0,65 € / cookie
- Packaging: web 0,78 € · cafetería 0,22 € · corporate 0,38 €
- Margen obrador: 60 % del margen bruto
- Marketing fijo: 1.350 €/mes (contenido 400, gestión de ads 300, ads 250, eventos 200, SEO 200)
- Asesoría 50 €/mes · autónomo 350 €/mes
- Salario de fundadora: 0 € al inicio

## Pendiente de revisar en el Excel

- La hoja **P&L → Sales forecast** tiene celdas con `#REF!` (referencias rotas).
- La fila "Focus" tiene coste de MP 0,00 €, lo que infla su margen.
- En el escenario optimista, los meses 8–9 tienen los costes de packaging de cafetería y corporate intercambiados.
- Escenario "producción interna" (EBITDA 2, alquiler de obrador, freelance) sin completar.
