SweetSnek provides logging clients for both [Python 2](https://github.com/BruebachL/sweetSnek/blob/master/honey_log/client/logging_client2.py) and [Python 3](https://github.com/BruebachL/sweetSnek/blob/master/honey_log/client/logging_client.py).

To get started with using the logging client, all you need to do is import it.

```Python
from honey_log.client.logging_client import LoggingClient
logging_client = LoggingClient("SSH")
```

from there on, reporting an event is as simple as calling report_event() with an appropriate HoneyPotEvent.

`nmap_submodule.report_event("tcp", HoneyPotTCPUDPEventContent(packet.src, packet.sport, packet.dport))`

This event is then enqueued in the logging clients output buffer. This buffer is flushed every second and sent to the logging server.

The logging server is the main way the framework should interact with **external** components. 