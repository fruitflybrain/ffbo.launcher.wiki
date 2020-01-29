### Amazon Machine Image

We provide an Amazon Machine Image (AMI) that is preloaded with all software and docker images needed to
run both NeuroNLP and NeuroGFX. The AMI is currently only available in **US-east-1 region**, and its AMI-ID is:
   
   `ami-0b2281724f769b5d8`

You can also use the following link to directly launch an instance:

https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-0b2281724f769b5d8

In order to run both NeuroNLP and NeuroGFX, a compute accelerated instance is needed, for example, `p2.xlarge` instance. If you only want to use NeuroNLP, you can choose a memory optimized instance. For best database results, use one with a local SSD storage with (150-300GB), e.g., `r5d.2xlarge` instance (note, however, that the data on the local SSD will be removed every time it is stopped).

By default, the FFBO service will run on port 8081 and 8082. Therefore, in the Security Group for the instance,
**you need to enable Custom TCP Rule for port 8081 and 8082**. If you intend to change the port configuration when launching the services, this rule in the Security Group needs to be modified accordingly.

### Configuration

Once you have launched an instance using the AMI, optionally, you can configure docker to use the local SSD storage, following [this page](https://github.com/fruitflybrain/ffbo.launcher/wiki/Configure-Docker-to-Use-Local-SSD-Storage-on-Amazon-EC2).

Now, navigate to the ffbo.launcher directory:

```bash
cd ffbo.launcher
git pull
git checkout (your desired branch)
```

It is recommended that you use a tmux session to launch and monitor the services (for a quick guide on tmux, see this [link](https://gist.github.com/MohamedAlaa/2961058)):

```bash
tmux
```

Enter the config.ini file. Perform configurations according the comments inside the config.ini file. You do not need to edit the IP address.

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

### Launching Services

Once you have configured the setup, you can launch all services (components) using

```bash
docker-compose up
```

If you would like to launch specific services (components), enter

```bash
docker-compose up [SERVICES...]
```

__NOTE__ There must be a running instance of ffbo.processor for all other components to function. If you are running on a single computer, make sure ffbo.processor is running.

See [Basic Usage](https://github.com/fruitflybrain/ffbo.launcher#basic-usage) for more docker-compose commands.

Once all services created, wait for 1 minute. Then, you can start using
- NeuroNLP at: http://*aws-public-ip*:8081
- NeuroGFX at: http://*aws-public-ip*:8082

Replace *aws-public-ip* with the public IP address or the domain name of your EC2 instance.

If you have problems launching these services, please see [troubleshooting](https://github.com/fruitflybrain/ffbo.launcher/wiki/Troubleshooting-For-Running-FFBO-on-Amazon-EC).


