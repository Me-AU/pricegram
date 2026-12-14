# Pricegram

I was the data engineer on Pricegram’s five-person founding team. We built a price comparison product for people shopping across Pakistani retailers. I worked on the shopping experience, the product data we needed and the pipeline that collected it. We reached the [NUST FICS 2023 finals](https://seecs.nust.edu.pk/wp-content/uploads/2025/05/BESE-2025-Graduate-Booklet.pdf#page=33).

## From retailer pages to comparable offers

I split the crawlers into two jobs. The first walked a retailer’s catalog and collected product links. The second opened each listing and extracted its price, model and specifications. When a store changed its product page, I could work on that parser without rewriting how we found products.

The [original retailer scripts](https://github.com/Me-AU/pricegram-crawler#the-team-project) include Czone, TechGlobe, Daraz, MegaPK and PriceOye. I worked on browser setup and error handling as well as extraction. Those scripts show the team project as we built it. The example below lets you follow two offers without depending on today’s store layouts.

## What changes the better deal?

Two shops sell the same lamp under slightly different model codes. One charges less for the item but adds delivery. How should a buyer compare the offers if only one shop lists a warranty?

[![The lower item price loses its advantage after delivery. One warranty remains unknown.](https://raw.githubusercontent.com/Me-AU/pricegram-crawler/main/example/comparison.png)](https://github.com/Me-AU/pricegram-crawler#reproduce-the-comparison)

[Try the offline comparison](https://github.com/Me-AU/pricegram-crawler#reproduce-the-comparison) · [Inspect the output](https://github.com/Me-AU/pricegram-crawler/blob/main/example/expected.json) · [See my crawler changes](https://github.com/Me-AU/pricegram-crawler#the-team-project)

This independent example uses fictional HTML pages. It traces discovery, extraction, model matching and delivered price without a live retailer or a running storefront.

## Components

| Component | Role |
|---|---|
| [Crawler](submodules/pricegram-crawler) | Discovers product URLs and extracts retailer-specific details and specifications. |
| [Backend](submodules/pricegram-backend) | Django application backend. |
| [Search](submodules/pricegram_search) | Python search component. |
| Frontend | Part of the original team project. This repository records its submodule reference. Access to the linked repository may be required. |

This repository is a team project index. The [submodule configuration](.gitmodules) records the original components. A complete live checkout depends on access to each service, including the frontend.
