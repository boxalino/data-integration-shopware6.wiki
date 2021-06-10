This package is used for the **data integration layer** on a Shopware6 setup.
This repository is the base to migrate the **Data Exporter Layer** to **Data Integration Layer**.

For a full Real Time User Experience (RTUX) project, the following dependencies apply:
1. [framework layer](https://github.com/boxalino/rtux-shopware)
2. [data integration layer](https://github.com/boxalino/data-integration-shopware6)
3. [integration layer](https://github.com/boxalino/rtux-integration-shopware)

In order to have a Shopware6 Boxalino deployment, a full data synchronization is required in order to create the data index for the configured account.

### About the Data Integration Strategies
To get familiar with integration options, please review the Confluence documentation 
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies

#### About the Data Integration Data Structure
The proposed Data Integration strategy will follow the required schemas documented in the public documentation: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure

Per already familiar Boxalino integration strategy, the integration is client-driven - part of the client`s Integration Layer plugin, as described: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/349601793/Shopware+6


## Prerequisites
1. Disable and remove the Data Exporter layer.
>The migration from the **Data Exporter Layer** ([exporter-shopware6](https://github.com/boxalino/exporter-shopware6)) must be done all-at-once, at least for the **delta** and **full** integrations.
2. rtux-shopware tag 3.1.0 or newer
3. Follow the [service integration guidelines](https://github.com/boxalino/data-integration-shopware6/wiki/Setup#4-integrate-the-services)

