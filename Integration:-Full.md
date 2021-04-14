## About
During a full data synchronization, the whole data index is being rewritten. This will allow for new products, new categories and new facet options to get synchronized in the SOLR index.

## Integration
This repository will provide the elements used for creating scheduled task and console commands.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

### Scheduled Task
Per Shopware6 standards, you can use the designed structures to create Scheduled Task.
The required code structures are:
1. the _Scheduled Task_ with task name & interval (ex: [DiFullTask for product](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/ScheduledTask/Product/Task/DiFullTask.php))
2. the _Scheduled Task handler_ with access to the scheduled task (ex: [FullDataIntegration for product](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/ScheduledTask/Product/FullDataIntegration.php))

A sample is available in the _Integration Layer_ for product:
https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-task.xml

### Console Commands

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/console boxalino:di:full:order ``
* `` php bin/console boxalino:di:full:product ``
* `` php bin/console boxalino:di:full:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino:di:full:product <account-name> ``