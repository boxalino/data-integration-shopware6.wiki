The instant update integration is described in the public documentation 
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392593619/Instant+Update

### Subscriber (Event Listener)
The instant data integration relies on the use of a _subscriber_. 
The subscriber is linked to the content (product, user, order) index event. It saves the updated IDs in a temporary table.

https://github.com/boxalino/rtux-integration-shopware/blob/3.1.0/src/Resources/config/services/di/product-subscriber.xml

### Integration
Similar to delta, the Instant can run as often as every 5min.
It is integrated with the help of a console command or Scheduled Task (Shopware6).

A sample for the instant integration is provided for the real-time update of product information (upon update):
https://github.com/boxalino/rtux-integration-shopware/blob/3.1.0/src/Resources/config/services/di/product-instant.xml

### Review requirements for this integration strategy https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#INSTANT-DATA-INTEGRATION