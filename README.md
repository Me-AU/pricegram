# Pricegram

As founding data engineer, I developed Pricegram with four teammates to help shoppers in Pakistan compare products. I built all five retailer integrations. Our search combined semantic ranking with field-by-field checks so a shopper could distinguish similar configurations and compare seller terms.

Two laptops can meet every requirement and still be different models. A shopper asks for a Core i5 laptop with 16 GB of RAM and a 512 GB SSD. [Pricegram turns those three requirements into seven queries](#how-a-shopper-finds-a-product), ranks candidates and checks the shortlisted specifications. The model number lets a shopper tell two otherwise similar offers apart.

Our five-person team reached the [NUST FICS 2023 finals](https://seecs.nust.edu.pk/wp-content/uploads/2025/05/BESE-2025-Graduate-Booklet.pdf#page=33).

**[From storefront to checkout](https://me-au.github.io/engineering-case-studies/story-pricegram.html)** · [Explore the five retailers](https://github.com/Me-AU/pricegram-crawler#the-team-project) · [Compare offers in your browser](https://me-au.github.io/engineering-case-studies/price.html)

~~~mermaid
flowchart LR
    A[Retailer catalogs] --> B[Discover listings]
    B --> C[Store-specific parsers]
    C --> D[Comparable offers]
    D --> E[Search and comparison]
~~~

*Product workflow. The original retailer scripts and the independent checkout example are linked separately below.*

## From retailer pages to comparable offers

I split the crawlers into two jobs. The first walked a retailer’s catalog and collected product links. The second opened each listing and extracted its price, model and specifications. When a store changed its product page, I could work on that parser without rewriting how we found products.

The [original retailer scripts](https://github.com/Me-AU/pricegram-crawler#the-team-project) cover Czone, TechGlobe, Daraz, MegaPK and PriceOye. I also worked on browser setup and error handling.

Take Czone. The [catalog script](https://github.com/Me-AU/pricegram-crawler/blob/main/Scraping/Czone/fetch_links.py) saves product links by category. The [product parser](https://github.com/Me-AU/pricegram-crawler/blob/main/Scraping/Czone/product_scraper.py) reads each page and writes JSON. It breaks the warranty into type, duration and unit, but leaves `delivery_fee` unset. Treating that blank as free shipping would give this offer an advantage the listing never established.

## How a shopper finds a product

The team’s [search example](https://github.com/geetu040/pricegram_search/blob/b2d5a74f4a45e02310e28ba519b7fd53604bb1d4/README.md) shows a shopper looking for a laptop with **a Core i5 processor, 16 GB of RAM and a 512 GB SSD**. The [search engine](https://github.com/geetu040/pricegram_search/blob/b2d5a74f4a45e02310e28ba519b7fd53604bb1d4/pricegram_search/engine.py) turns the seven possible nonempty combinations into vectors and ranks products by their average cosine similarity to those queries. It fetches the shortlisted records by ID, then [checks their individual fields](https://github.com/geetu040/pricegram_search/blob/b2d5a74f4a45e02310e28ba519b7fd53604bb1d4/pricegram_search/utils.py) to reorder results within each group.

Two different laptops could meet all three requirements. Search narrows the field. Comparing prices still requires checking that the offers describe the same model and configuration.

## What changes the better deal?

In the [fictional laptop comparison](https://me-au.github.io/engineering-case-studies/story-pricegram.html#shortlist), Arc Supply and Elm Market list the same Orion 14 configuration. Arc’s item price is PKR 150 lower. At PKR 300 for delivery, Elm costs PKR 150 less at checkout. Only Arc lists a one-year warranty. The offline parser exercise uses a separate desk lamp fixture to test two spellings of its model number.

[![The lower item price loses its advantage after delivery. One warranty remains unknown.](https://raw.githubusercontent.com/Me-AU/pricegram-crawler/main/example/comparison.png)](https://github.com/Me-AU/pricegram-crawler#reproduce-the-comparison)

[Try the offline comparison](https://github.com/Me-AU/pricegram-crawler#reproduce-the-comparison) · [Inspect the output](https://github.com/Me-AU/pricegram-crawler/blob/main/example/expected.json) · [See my crawler changes](https://github.com/Me-AU/pricegram-crawler#the-team-project)

The example runs on local HTML pages. Its small model-code matching rule is specific to the two listings. It lets you trace discovery, extraction and the final price without running the team’s search service or a live storefront.

## Testing Pricegram

We reached the NUST FICS finals in 2023. In 2024, we tested Pricegram from two perspectives.

| Who encounters the problem? | What we checked |
|---|---|
| The engineer maintaining a retailer integration | We tested page-count boundaries and invalid inputs, and used test doubles for the browser and file writes. |
| The shopper returning to an earlier search | We asked students to find their favorites, open price history and navigate to the chatbot in a Maze usability study. |

As founding data engineer, I also worked on the business model. We considered affiliate commissions and advertising. The question for the product was whether shoppers could compare offers fairly when retailers described the same machine differently.

[See the test scenarios](https://me-au.github.io/engineering-case-studies/story-pricegram.html#testing) · [Inspect the original retailer integrations](https://github.com/Me-AU/pricegram-crawler#the-team-project)

## Components

| Component | Role |
|---|---|
| [Crawler](submodules/pricegram-crawler) | Discovers product URLs and extracts retailer-specific details and specifications. |
| [Backend](submodules/pricegram-backend) | Django application backend. |
| [Search](submodules/pricegram_search) | Python search component. |
| Frontend | Part of the original team project. This repository records its submodule reference. Access to the linked repository may be required. |

This repository is a team project index. The [submodule configuration](.gitmodules) records the original components. A complete live checkout depends on access to each service, including the frontend.
