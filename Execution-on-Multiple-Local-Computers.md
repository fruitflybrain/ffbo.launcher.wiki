### Configuration

Navigate to the main directory of this repository on all computers. First, obtain the IP address of the machine that you will run FFBO processor. The IP address can be obtained by `ifconfig`, or using `hostname -I` on Linux or `hostname` on Mac (if there is more than one space-delimited output, use the first one).

Enter the config.ini file. Configure the 'ip' option under the `SERVER` header with the IP address of the machine you will use to run ffbo.processor. Perform any other configurations according the comments inside the config.ini file. Make sure configurations are the same across all computers.

If you have changed the port configuration in the config.ini file, you will need to configure the ports that Docker Compose exposes. To do this, enter the docker-compose.yml file of the machine you are running ffbo.processor from. Set the port configuration under `ffbo.processor` as follows:

```yaml
ports:
            - target: {NLP/port from config.ini}
              published: {NLP/expose-port from config.ini}
              protocol: tcp
              mode: host
            - target: {GFX/port from config.ini}
              published: {GFX/expose-port from config.ini}
              protocol: tcp
              mode: host
```

Now, you're ready to run the components using Docker Compose.

### Launching Services

For each computer you are running on, start a subset of the services (components) using

```bash
docker-compose up [SERVICES...]
```

For Linux users, `sudo` is required to use docker. If you do not want to use `sudo` when you use the docker command, create a Unix group called docker and add users to it, see [instructions](https://docs.docker.com/install/linux/linux-postinstall/).

__NOTE__ There must be a running instance of ffbo.processor on your network for all other components to function.

__NOTE__ You cannot have more than one instance of a component with the same config.ini on the same network.

See [Basic Usage](https://github.com/fruitflybrain/ffbo.launcher#basic-usage) for more docker-compose commands.

Once all services created, wait for 1 minute. Then, you can start using
- NeuroNLP at: http://*processor-ip*:8081
- NeuroGFX at: http://*processor-ip*:8082

where *processor-ip* is the IP address you entered into the config.ini file.
