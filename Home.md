# UK House Price Index (UKHPI) open data application

This is the repo for the application that presents UKHPI open data on behalf of
Land Registry (England and Wales), Registers of Scotland, Land and Property
Services (Northern Ireland) and the UK Office for National Statistics (ONS).

Please see the other repositories in the [HM Land Registry Open
Data](https://github.com/epimorphics/hmlr-linked-data/) project for more
details.

Development work was carried out by [Epimorphics
Ltd](http://www.epimorphics.com), funded by [HM Land
Registry](https://www.gov.uk/government/organisations/land-registry).

Code in this repository is open-source under the MIT license. The UKHPI data
itself is freely available under the terms of the [Open Government
License](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)

## Operator Notes
TODO

## Table of Contents for Developer Notes
- [Additional Information](https://github.com/epimorphics/ukhpi/wiki/Additional-Information)
  * [Coding standards](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#coding-standards)
  * [Tests](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#tests)
  * [Runtime Configuration environment variables](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#runtime-configuration-environment-variables)
  * [Issues](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#issues)
  * [Deployment](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#deployment)
    + [entrypoint.sh features](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#entrypointsh-features)
  * [Rails script tasks](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#rails-script-tasks)
  * [Prometheus monitoring](https://github.com/epimorphics/ukhpi/wiki/Additional-Information#prometheus-monitoring)
- [Outline domain model](#outline-domain-model)
- [Running the app](https://github.com/epimorphics/ukhpi/wiki/Running-the-app)
  * [Installing dependencies](https://github.com/epimorphics/ukhpi/wiki/Running-the-app#installing-dependencies)
  * [Running it locally](https://github.com/epimorphics/ukhpi/wiki/Running-the-app#running-it-locally)
  * [As a Docker image](https://github.com/epimorphics/ukhpi/wiki/Running-the-app#as-a-docker-image)
  * [Development and Production mode differences](https://github.com/epimorphics/ukhpi/wiki/Running-the-app#development-and-production-mode-differences)
  * [Running the complete HMLR suite locally](https://github.com/epimorphics/ukhpi/wiki/Running-the-app#running-the-complete-hmlr-suite-locally)
- [Running the Data API](https://github.com/epimorphics/ukhpi/wiki/Running-the-Data-API)
  * [Prerequisites](https://github.com/epimorphics/ukhpi/wiki/Running-the-Data-API#prerequisites)
  * [Running the API](https://github.com/epimorphics/ukhpi/wiki/Running-the-Data-API#running-the-api)
- [Updating geographies](https://github.com/epimorphics/ukhpi/wiki/Updating-geographies)