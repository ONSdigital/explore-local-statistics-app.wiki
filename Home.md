> [!IMPORTANT]  
> **These docs are out of date. Please view the [latest API docs here](https://github.com/ONSdigital/explore-local-statistics-app/blob/develop/docs/api/README.md).**

These pages describe the design for the Explore Local Statistics (ELS) internal/private API. Start with the [API overview](API-overview) page if you want a sense of how the API works and how the data is maintained.

> **CAUTION! This API is not intended for use by non-ONS web applications. Its structure may change without notice, and it has a CORS policy that prevents cross-origin HTTP requests in web browsers.**

The API is structured into the following endpoints:

| Name | Endpoint | Purpose |
| ---- | -------- | ------- |
| [Data](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-data) | /api/v1/data | Requesting and filtering data at an observation level |
| [Metadata](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-metadata) | /api/v1/metadata | Requesting taxonomy (topic hierarchy) and metadata for datasets |
| [Geography](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-geographic-information) | /api/v1/geo | Requesting geographic metadata, hierarchies and boundaries |

The data formats available from the data endpoint are [described on this page](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Data-formats).