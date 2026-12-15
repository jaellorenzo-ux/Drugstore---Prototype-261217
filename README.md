# Drugstore - Prototype 261217

Public, static Picnic drugstore prototype based on the approved Figma review build. The site includes Home, Search, toothpaste and shower-gel results, and their linked product pages.

Open the public prototype: https://jaellorenzo-ux.github.io/Drugstore---Prototype-261217/

The product names, images, prices, promotions, and Kruidvat comparisons are design fixtures. PDP descriptions and highlights were copied from Snowflake product data on 15 December 2026 and are embedded as a static snapshot. The site makes no runtime connection to Picnic, Snowflake, Salesforce, or a live commerce system.

GitHub Pages is deployed by `.github/workflows/deploy.yml`. It expands the three `drugstore-prototype-261217-site.part-*` files, then the seven `drugstore-prototype-261217-assets-patch.part-*` files, then the `drugstore-prototype-261217-update-20261215.tar.gz` overlay with the latest page bundle and highlight icons.

Picnic branding and product imagery remain the property of their respective owners. No license to reuse those assets is granted by this repository.
