## About
During a full data synchronization, the whole data index is being rewritten. This will allow for new products, new categories and new facet options to get synchronized in the SOLR index.

During a delta data synchronization, the product properties get updated (stock, visibility, status, etc). This will not add new products to the data index.

## Integration
The full & delta data integrations are managed with the use of CLI commands.
This will facilitate dynamic configuration for your project crons.

In order to integrate a ScheduledTask for a delta data sync, please follow the Shopware6 documentation.

## CLI run

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

`` php bin/console boxalino:di:full:order ``
`` php bin/console boxalino:di:full:product ``
`` php bin/console boxalino:di:full:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino:di:full:product <account-name> ``