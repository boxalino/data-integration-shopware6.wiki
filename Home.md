The proposed Data Integration strategy will follow the required schemas documented in the public documentation: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure


Per already familiar Boxalino integration strategy, the integration is client-driven - part of the client`s Integration Layer plugin, as described: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6

This repository is the base to migrate the **Data Exporter Layer** to **Data Integration Layer**.

The migration from the **Data Exporter Layer** ([exporter-shopware6](https://github.com/boxalino/exporter-shopware6)) must be done all-at-once, at least for the **delta** and **full** integrations.

## Prerequisites
1. Disable and remove the Data Exporter layer.
2. Follow the [setup guidelines]()

