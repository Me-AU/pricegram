# Pricegram

Pricegram was a team project that made it easier to compare products across online stores. The team reached the finals of NUST’s FICS 2023 program. [NUST SEECS graduate booklet](https://seecs.nust.edu.pk/wp-content/uploads/2025/05/BESE-2025-Graduate-Booklet.pdf#page=33)

## Components

| Component | Role |
|---|---|
| [Crawler](submodules/pricegram-crawler) | Discovers product URLs and extracts retailer-specific details and specifications. |
| [Backend](submodules/pricegram-backend) | Django application backend. |
| [Search](submodules/pricegram_search) | Python search component. |
| Frontend | Part of the original team project. This repository records its submodule reference. Access to the linked repository may be required. |

I contributed to the crawler and data pipeline, including script organization, retailer-specific error handling and browser-driver setup. For a concrete example, look at the Czone and TechGlobe code in the [crawler repository](https://github.com/Me-AU/pricegram-crawler).

This repository is a project index. [The submodule configuration](.gitmodules) records the component repositories. The availability of each linked component determines whether a complete checkout can be reproduced.
