## About
During a delta data synchronization, the product properties get updated (stock, visibility, status, etc). This will not add new products to the data index.

### Requirements
1. The delta data sync must not run while a full data sync is being processed. This means:
* depending on the store size, no delta must run up to 20-30min after a full data sync has been triggered
2. The delta DI can be requested as frequent as every hour or every 30min.


## Integration
This repository will provide the elements used for creating scheduled task and console commands.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

### Scheduled Task
Per Shopware6 standards, you can use the designed structures to create Scheduled Task.
The required code structures are:
1. the _Scheduled Task_ with task name & interval (ex: [DiDeltaTask for product](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/ScheduledTask/Product/Task/DiDeltaTask.php))
2. the _Scheduled Task handler_ with access to the scheduled task (ex: [DeltaDataIntegration for product](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/ScheduledTask/Product/DeltaDataIntegration.php))

A sample is available in the _Integration Layer_ for product:
https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-task.xml

>More information on how ScheduledTask work, please consult with the [Shopware6 documentation](https://docs.shopware.com/en/shopware-6-en/tutorials-and-faq/creating-scheduled-tasks).

### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/console boxalino:di:delta:order ``
* `` php bin/console boxalino:di:delta:product ``
* `` php bin/console boxalino:di:delta:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/console boxalino:di:delta:product <account-name> ``

### Review available Integration Strategies https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#DELTA-DATA-INTEGRATION