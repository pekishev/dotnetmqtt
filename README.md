# dotnetmqtt

**dotnetmqtt** is a lightweight .NET console service that subscribes to MQTT topics and runs shell commands when matching messages arrive. It supports parameterized commands (pulling arguments from topic wildcards and/or payload), optional result publishing, and is designed to integrate smoothly with voice assistants (e.g., **Yandex Alice**) and home-automation brokers.

## Highlights

- 🔌 **MQTT → Shell bridge**: trigger scripts or executables from MQTT messages  
- 🧩 **Advanced parameterization**: fill command args using topic wildcards and message payload  
- 🔁 **Publish results back**: optionally publish exit code/stdout/stderr to a response topic  
- 🧿 **Idempotent & robust**: configurable QoS, timeouts, and kill-on-timeout  
- 🧰 **Cross-platform**: works on Windows, Linux, and containers (runs on .NET)

## Typical use cases

- Voice command like “*Alice, turn on the projector*” → MQTT intent → run `projector_on.sh`  
- IoT button event → run a local tool with parameters from the message payload  
