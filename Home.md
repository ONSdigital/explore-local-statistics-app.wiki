These pages describe the design for the Explore Local Statistics (ELS) internal/private API that is currently in development.

The API is structured into the following endpoints:

| Name | Endpoint | Purpose |
| ---- | -------- | ------- |
| [Data](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-data) | /api/v1/data | Requesting and filtering data at an observation level |
| [Metadata](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-metadata) | /api/v1/metadata | Requesting taxonomy (topic hierarchy) and metadata for datasets |
| [Geography](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Requesting-geographic-information) | /api/v1/geo | Requesting geographic metadata, hierarchies and boundaries |

The data formats available from the data endpoint are [described on this page](https://github.com/ONSdigital/explore-local-statistics-app/wiki/Data-formats).