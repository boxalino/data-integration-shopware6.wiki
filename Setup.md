In order to use the provided repository, it is sufficient to add it to your Shopware6 project.

## Setup
1. Add the plugin to your project via composer
``composer require boxalino/data-integration-shopware6``

2. Activate the plugin per Shopware use
``./bin/console plugin:refresh``
``./bin/console plugin:install --activate --clearCache BoxalinoDataIntegration``
  
3. Setup the [prerequisites](https://github.com/boxalino/data-integration-shopware6/wiki) described in the wiki.

4. Log in your Shopware admin and configure the plugin with the configurations provided for your setup
Shopware Admin >> Settings >> System >> Plugins >> Boxalino Data Integration for Shopware v6

5. In order to kick off your account, a full export is required. 
For this, please set configuration per Sales Channel and disable the plugin where it is not in use. **The Headless channel must have the plugin disabled.**
In order to execute the data integration, follow [the data integration steps](https://github.com/boxalino/exporter-shopware6/wiki/Full-data-sync).
``./bin/console boxalino:di:<mode>:<type>``

6*. If the plugin configurations are not displayed, they can be accessed via direct link:
``admin#/sw/plugin/settings/BoxalinoDataIntegration``

The exporter will log it's process in a dedicated log _./var/log/boxalino-di-**type**-**env**.log_ 

6. Check more integration features in our guidelines suggestions https://github.com/boxalino/rtux-integration-shopware OR in [the package wiki](https://github.com/boxalino/data-integration-shopware6/wiki)