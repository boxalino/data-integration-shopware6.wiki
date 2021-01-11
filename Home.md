The proposed Data Integration strategy will follow the required schemas documented in the public documentation: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure

This repository is the base to migrate the Boxalino Data Integration strategies to GCP.

The migration from the Data Exporter Layer ([exporter-shopware6](https://github.com/boxalino/exporter-shopware6)) will happen gradually:
1. **Instant Update** feature to replace the _delta_ syncs

Per already familiar Boxalino integration strategy, the integration is client-driven - part of the client`s Integration Layer plugin, as described: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6


