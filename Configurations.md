> If your project has the [Data Exporter Layer](https://github.com/boxalino/exporter-shopware6) integrated, please disable.

In the Shopware 6 admin, the configurations are in the **Settings >> System >> Plugins >> Boxalino Data Integration for Shopware v6** path (or _admin#/sw/plugin/settings/BoxalinoDataIntegration_)

> The configurations must be set **for every Sales Channel individually.** Please do not activate the DI processes globally.

### General Configurations
   * _Active_ : must be activated on the Sales Channel that use the new DI strategy;  must be disabled for the _Headless_ ones.
   * _Account_ is provided by Boxalino on your account kick-off.
   * When **"_Use Development Data Index_"** is enabled, the exporter will update the [dev data index](https://github.com/boxalino/exporter-shopware6/wiki/SOLR-data-indexes). 
   * _Test mode_, when enabled, will log the content of the export in a <root>/var/log/boxalino-di-**env**.log file
   * _Data Integration Key_ and _Data Integration Secret_ are the [ADMIN role credentials](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/713785345/API+Credentials) for the given **account and data index mode** 
   * Product, Orders and Customers export the data based on the configured _Data Integration Batch Size_. The purpose is to minimize the load on your server (so content will get exported in batches of the configured size). Set a higher value (100000) if you do not need the batch export.

#### Full Data Integration Configuration
   * _Allow Product Data Integration_ will control the full product data sync, if it has been integrated.
   * _Enable User Data Integration_ will control the full user data sync, if it has been integrated.
   * _Enable Order Data Integration_ will control the full order data sync, if it has been integrated.
   * _Threshold_ is to be configured by the integrator. Purpose: after a full export is received, the export will update your data index if there are at least the amount of declared items per your threshold configuration.
   * _Full Data Integration Endpoint_ is the public service to which the full data syncs requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)

#### Delta Integration Configuration
   * _Allow Product Data Integration_ will control the delta product data sync, if it has been integrated.
   * _Enable User Data Integration_ will control the delta user data sync, if it has been integrated.
   * _Enable Order Data Integration_ will control the delta order data sync, if it has been integrated.
   * _Outsource_ will load the doc_attribute & doc_attribute_value from the latest available FULL. Purpose is to make the delta faster by only exporting product information and not the attribute data.
   * _Delta Data Integration Endpoint_ is the public service to which the full data syncs requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)

> Full & Delta data integration processes can be handled with the use of CLI commands. Please review the wiki pages in regards to Integrations.


#### Instant Update Configuration
   * _Allow Instant Product Update_ will control the product real time data sync, if it has been integrated.
> For product instant update integration - review the wiki page **Integration**
> Other real-time data updates (order, customers) are not part of the repository. The flags can be used by the clients` integration team for development purposes.
   * _Enable User Data Integration_ will control the user real time data sync, if it has been integrated.
   * _Enable Order Data Integration_ will control the order real time data sync, if it has been integrated.
   * _Instant Update Endpoint_ is the public service to which the Instant Update requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)

#### Scheduler Configuration
_Available as of **tag 3.4.2**_
> Scheduler was introduced in order to restrict the hourly run of the Shopware6 ScheduledTask element. It will allow configuration for the time range when it is allowed to run the delta/instant syncs. The local hour, based of the PHP configurations of the server, is compared to the configured start / end hour. It is possible to declare ranges like from 4 - 23 or from 8 - 3)

 * _Enable Scheduler_ will enable the control of DI exports.
 * _Daily Start Hour_ is used to declare the beginning of delta/instant exports 
 * _Daily End Hour_ is used to declare the end of the cycle 

