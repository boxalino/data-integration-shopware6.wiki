
In the Shopware 6 admin, the configurations are in the Settings >> System >> Plugins >> Boxalino Data Integration for Shopware v6 path (or admin#/sw/plugin/settings/BoxalinoDataExporter)

> The configurations must be set **for every Sales Channel individually.**

### Configurations
   * _Active_ : must be activated on the Sales Channel that use the new DI strategy;  must be disabled for the _Headless_ ones.
   * _Account_ is provided by Boxalino on your account kick-off.
   * When **"_Use Development Data Index_"** is enabled, the exporter will update the [dev data index](https://github.com/boxalino/exporter-shopware6/wiki/SOLR-data-indexes). 
> If your setup has the Data Exporter Layer integrated, use same **Account** and **Use Development Data Index** configurations.
   * _Test mode_, when enabled, will log the content of the export in a <root>/var/log/boxalino-di-**env**.log file

#### Instant Update
   * _Enable Instant Update_ will allow your setup to make Instant Update requests
   * _Instant Update Access Key_ and _Instant Update Access Secret_ is provided by Boxalino
   * _Instant Update Endpoint_ is the public service to which the Instant Update requests are made
   