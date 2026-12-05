# Changelog

All notable changes to this package are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Removed

- Types for `GET /api/products` and `GET /api/products/:id/price-history`, which the API no longer serves:
  `Product`, `ProductStore`, `ProductStoreOffer`, `CanonicalProduct`, `CanonicalProductWithProducts`,
  `CanonicalProductListItem`, `ProductsResponse`, `PricePoint`, `StoreHistory`, `VariantHistory` and
  `PriceHistoryResponse`. For price history use `CanonicalPriceHistory` (`GET /api/catalog/:id/price-history`).

### Fixed

- `SetupOwnersBody`, `SetupOwnersResponse`, `CatalogItemPrice`, `CatalogListItem`, `CatalogItemsFacets`,
  `CatalogItemsResponse` and `CatalogItemsSort` can now be imported from the package entry point.
