# D&D 2024 — Dominios de clérigo: traducción al español

**Español** | [English](README.en.md)

<p align="center">
  <img src="docs/foundry/assets/banner-cleric-domains.webp" alt="D&D5e Cleric Domains: traducción al español">
</p>

![Foundry minimum](https://img.shields.io/badge/Foundry_min-14.367%2B-green) ![Foundry verified](https://img.shields.io/badge/Foundry_verified-14.371-blue) ![dnd5e minimum](https://img.shields.io/badge/dnd5e_min-6.0.3%2B-blue) ![dnd5e verified](https://img.shields.io/badge/dnd5e_verified-6.1.2-blue) ![Babele minimum](https://img.shields.io/badge/Babele_min-2.9.1%2B-orange) ![PHB 2024 required](https://img.shields.io/badge/PHB_2024-required-orange)

![Foundry VTT](https://img.shields.io/badge/Foundry_VTT-14.367%2B-green)
![dnd5e](https://img.shields.io/badge/dnd5e-6.0.3%2B-blue)
[![Última versión](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es?label=versi%C3%B3n)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases/latest)
[![Descargas totales](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/total?label=descargas%20totales)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases)

Traducción mediante Babele para **D&D 2024 — Cleric Domains**. Traduce por identificador estable las tres carpetas y los 19 documentos del compendio, sin duplicar ni reemplazar contenido del módulo base.

## Estado

La versión **1.14.3** se verificó con Foundry VTT **14.371**, D&D5e **6.1.2**, Cleric Domains **1.14.2**, Babele **2.9.1** y Player’s Handbook 2024 **3.0.0**.

## Requisitos

- Foundry VTT 14.367 o posterior.
- El sistema dnd5e 6.0.3 o posterior.
- `dnd5e-2024-cleric-domains` 0.0.2 o posterior. Usa 1.14.2 para las correcciones de Tempestad.
- El módulo oficial PHB 2024, versión 2.2.0 o posterior.
- Babele 2.9.1 o posterior.

## Instalación

Instala el módulo desde Foundry con este manifiesto:

```text
https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases/latest/download/module.json
```

## Activación y uso

Activa esta traducción, el módulo base, Babele, el PHB 2024 y dnd5e. Selecciona español como idioma de Foundry y recarga el mundo. Las copias importadas no se sincronizan automáticamente.

En el Dominio de la Tempestad, **Recordatorio de vuelo** es la actividad de Nacido de la Tormenta. Ira de la Tormenta conserva la elección de relámpago o trueno y el medio daño al superar la salvación.

## Actualización

Actualiza primero el módulo base y después esta traducción. La traducción conserva los identificadores estables del contenido original, por lo que no modifica avances, UUID ni datos mecánicos almacenados.

## Contenido incluido

Traduce los valores visibles de `source`, actividades, `range`, `target` y efectos. El título visible `Subclass Features` se presenta como `Rasgos de subclase` sin cambiar los avances ni sus IDs.

## Limitaciones

Solo se traducen campos visibles; los datos mecánicos del módulo base permanecen intactos.

## Soporte y contribuciones

Comunica incidencias en el [repositorio de la traducción](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/issues).

## Desarrollo

El contrato completo de IDs está en `LOCALIZATION.md` del módulo base. Antes de publicar, ejecuta `npm test`: la prueba compara las 19 entradas, las tres carpetas y todos los IDs anidados con `dnd5e-2024-cleric-domains/data/`.

## Capturas de pantalla

Los tres dominios de clérigo incluidos en la traducción:

![Dominios del Conocimiento, la Naturaleza y la Tempestad](docs/foundry/assets/three-cleric-domains.png)

Selección de un dominio de clérigo al alcanzar el nivel 3, con la traducción española activa:

![Selector de dominio de clérigo de nivel 3 en español](docs/foundry/assets/screenshots/Cleric-level3-choise-school-es.png)

La misma pantalla con el compendio base en inglés:

![Level 3 Cleric domain selector in English](docs/foundry/assets/screenshots/Cleric-level3-choise-school-en.png)

Consulta también la [descripción pública para Foundry](docs/foundry/description-foundry.html).

## Licencia y créditos

Consulta [LICENSE.md](LICENSE.md) y [CHANGELOG.md](CHANGELOG.md). Las versiones publicadas incluyen el ZIP instalable, un `module.json` externo y `SHA256SUMS.txt`.
