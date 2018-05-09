### Step 1. Edit the node's `config.json` file.

This file is located in the following places:

| OS  | Where to find config.json |
| ------------- | ------------- |
| Linux  | `~/RaiBlocks/config.json` |
| MacOS  | `~/Library/RaiBlocks/config.json` |
| Windows  | `C:\Users\<user>\AppData\Local\RaiBlocks\config.json` |

Set the following three properties in that file:

    "callback_address": "::ffff:127.0.0.1", // Callback IP address, in sample IPv4 localhost
    "callback_port": "3000", // Callback port
    "callback_target": "/", // Callback target, in sample root of callback listening server

### Step 2. Restart your node

Restart your node to have the configuration changes take effect.

### Special info for docker images

Nodes running the `nanocurrency/nano` docker image will need to do the following in order for the docker container to post its callback to localhost.

**MacOS and Windows Docker**

If you are using Docker-for-mac or Docker-for-Windows 18.03+, just set the `callback_address` in `config.json` to the following:

    "callback_address": "host.docker.internal", // Callback IP address, in sample IPv4 localhost

**Linux Docker**

Unfortunately the above doesn't work yet for Docker-for-Linux. Instead you will need to use `--net="host"` in your docker run command, then 127.0.0.1 in your docker container will point to your docker host.

### Troubleshooting

If your node is not able to POST to the server, it will be logging errors saying so.

| OS  | Where to find your logs |
| ------------- | ------------- |
| Linux  | `~/RaiBlocks/logs` |
| MacOS  | `~/Library/RaiBlocks/logs` |
| Windows  | `C:\Users\<user>\AppData\Local\RaiBlocks\logs` |


