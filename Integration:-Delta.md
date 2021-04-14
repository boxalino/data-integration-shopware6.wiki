## About
During a delta data synchronization, the product properties get updated (stock, visibility, status, etc). This will not add new products to the data index.

### Requirements
1. The delta data sync must not run while a full data sync is being processed. This means:
* depending on the store size, no delta must run up to 20-30min after a full data sync has been triggered
2. The delta DI can be requested as frequent as every hour or every 30min.


## Integration
This repository will provide a CLI command. This will facilitate dynamic configuration for your project crons.
In order to integrate a ScheduledTask for a delta data sync, please follow the Shopware6 documentation.

## CLI run

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/console boxalino:di:delta:order ``
* `` php bin/console boxalino:di:delta:product ``
* `` php bin/console boxalino:di:delta:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino:di:delta:product <account-name> ``