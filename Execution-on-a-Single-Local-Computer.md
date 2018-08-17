### Configuration

Navigate to the main directory of this repository. Enter the following command to extract the IP address of the machine you're running on (if there is more than one space-delimited output, use the first one).

```bash
hostname -I
```

Enter the config.ini file. Configure the 'ip' option under the `SERVER` header with the first IP address outputted by `hostname -I`. Perform any other configurations according the comments inside the config.ini file.

If you have changed the port configuration in the config.ini file, you will need to additionally configure the ports that Docker Compose exposes. To do this, enter the docker-compose.yml file. Set the port configuration under `ffbo.processor` as follows:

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

### Execution

Once you have configured the setup, you can launch all services (components) using

```bash
sudo docker-compose up
```

If you would like to launch specific services (components), enter

```bash
sudo docker-compose up [SERVICES...]
```

__NOTE__ There must be a running instance of ffbo.processor for all other components to function. If you are running on a single computer, make sure ffbo.processor is running.