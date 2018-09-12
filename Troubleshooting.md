Some notes to troubleshoot if anything during the test doesn't work

* **MQTT clientID**: you can't have two clients (publishers, subscribers) with the same clientID connected yo the same broker; The second one is disconnected by the broker. If you see unexpected disconnections verify this.
* 