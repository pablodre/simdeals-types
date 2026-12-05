# AGENTS.md — simdeals-types

Tipos TypeScript compartidos que describen la API del catálogo de SimDeals (repo `simdeals`, `apps/api`), el contrato
con Simdeck. Solo tipos: sin runtime, sin build, sin dependencias.

## Estructura

```
src/index.ts          Re-exporta todo con `export type { ... }`
src/catalog.ts        La API de Simdeck: CanonicalOffer/CanonicalOffers/OffersResponse (GET /api/catalog/offers),
                      CatalogItem/CatalogResponse (GET /api/catalog), CreateCanonicalBody/CreateCanonicalResponse
                      (POST /api/catalog/canonicals) y CanonicalPriceHistory (GET /api/catalog/:id/price-history),
                      más los tipos de ofertas, facetas y propietarios que ahí se declaran
```

Se llama `@pablodre/simdeals-types`. Hoy ningún repo lo declara como dependencia.
`package.json` apunta `main`/`types`/`exports` directamente a `src/index.ts`; el consumidor compila el TS.

## Reglas

- Estos tipos son el contrato de toda la API de Simdeck: `GET /api/catalog/offers` (`OffersResponse`),
  `GET /api/catalog` (`CatalogResponse`), `POST /api/catalog/canonicals` (`CreateCanonicalBody` /
  `CreateCanonicalResponse`) y `GET /api/catalog/:id/price-history` (`CanonicalPriceHistory`).
  La fuente de verdad es `simdeals/apps/api/src/catalog/catalog.types.ts` (copia idéntica): compara siempre con ese
  código antes de cambiar nada.
- **Aquí no van valores**, solo tipos: los límites y constantes de esa copia (longitudes máximas, cuántos artículos
  puede pedir un usuario al día) se cuentan en los comentarios, no se exportan como `const`.
- Los endpoints de `/api/catalog` (menos `offers`) piden el token del entorno; en Simdeck es `SIMDEALS_API_TOKEN`.
- Los precios (`OffersResponse`, `CanonicalPriceHistory`) son enteros en **céntimos**.
- Fechas son strings ISO (`CatalogPricePoint.date`).
- Campos que pueden faltar en BD se tipan `T | null`, no opcionales.
- Todo tipo nuevo debe re-exportarse en `src/index.ts` con `export type`. Imports relativos con extensión `.js`.
- Comprueba con `npx tsc --noEmit` (no hay tests ni scripts).

## Publicar un cambio

1. Commit + push a `main` (no hay versionado semántico; `version` en `package.json` no se usa).
2. Quien consuma el paquete lo actualiza para recoger el nuevo commit (hoy nadie lo declara como dependencia).
