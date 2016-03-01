# Full Device Scenario
## Overview
From discussions with a couple of potential Quarks users some themes are emerging.
* Multiple applications may need to run on a device within the same provider (container)
* Applications may be added or removed as time goes on
* Applications within the same provider need to exchange data, say in a publish-subscribe model.
  * This is also required when a single connection is used to communicate with the IoT scale message hub, so multiple applications need to send data to the message hub without having an individual connection. So almost a Quarks system application that is responsible for publishing to and subscribing from the IoT message hub, and then Quarks apps can publish to a topic that is subscribed to by the ioTDevice app for subsequent sending up to the message hub.
* Applications need to be controlled from the back-end, e.g. started stopped etc.
# 