The instant update integration is described in the public documentation 
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/392593619/Instant+Update

### Subscriber (Event Listener)
The instant data integration events are integrated with the help of _subscribers_.
The Instant is triggered when the index event is fired (ex: on content update)

A sample for the instant integration is provided for the real-time update of product information (upon update):
https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-instant.xml