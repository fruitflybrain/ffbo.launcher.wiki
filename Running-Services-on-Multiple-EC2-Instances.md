### Amazon Machine Image

We provide an Amazon Machine Image (AMI) that is preloaded with all software and docker images needed to
run both NeuroNLP and NeuroGFX. **The AMI is currently only available in US-east-1 region** (if you prefer to work in another EC2 region, please copy the AMI to that region), and its AMI-ID is:
   
   `ami-0b2281724f769b5d8`

You can also use the following link to directly launch an instance:

https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-0b2281724f769b5d8

You can launch several instances using the AMI and run on them difference services. This is particularly useful, when there are different system requirements for different components. For example, the NeuroArch Component that hosts the NeuroArch database can be run on a storage optimized or memory optimized instance, while
Neurokernel Component needs to be run on a compute accelerated instance that has CUDA enabled GPUs.
This page guide you through setting up services on multiple EC2 instances.

In the example here, we will run FFBO processor, NeuroArch Component and NLP Component on one instance and
Neurokernel Component on another. We refer to the former instance as Instance 1, and the latter as Instance 2.

By default, the FFBO service will run on port 8081 and 8082. Therefore, in the Security Group for Instance1,
you need to enable Custom TCP Rule for port 8081 and 8082. If you intend to change the port configuration when launching the services, this rule in the Security Group needs to be modified accordingly. Instance 2 that hosts Neurokernel Component does not require a special TCP rule.


### Configuration

Once you have launched the two instances using the AMI, navigate to the ffbo.launcher directory on both instances:

```bash
cd ffbo.launcher
```

It is recommended that you use a tmux session to launch and monitor the services (for a quick guide on tmux, see this [link](https://gist.github.com/MohamedAlaa/2961058)):

```bash
tmux
```

Enter the config.ini file. Perform configurations according the comments inside the config.ini file. For Instance 1 where FFBO processor resides, you do not need to specify `ip`. For Instance 2, you need to set the `ip` field with the public IP address of Instance 1.

Make sure the rest of the configurations on the two instances matches.

If you have changed the port configuration in the config.ini file on Instance 1, you will need to additionally configure the ports that Docker Compose exposes. To do this, enter the docker-compose.yml file. Set the port configuration under `ffbo.processor` as follows:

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

Once you have configured the setup, you can launch on Instance 1 the following services:

```bash
docker-compose up ffbo.processor ffbo.neuroarch_component ffbo.nlp_component
```

and on Instance 2:

```bash
docker-compose up ffbo.neurokernel_component
```

You can also start the services in detached mode by using `-d` option after `docker-compose up`.
See [Basic Usage](https://github.com/fruitflybrain/ffbo.launcher#basic-usage) for more docker-compose commands.

Once all services created, wait for 1 minute. Then, you can start using
- NeuroNLP at: http://*instance1-public-ip*:8081
- NeuroGFX at: http://*instance1-public-ip*:8082

Replace *instance1-public-ip* with the public IP address or the domain name of Instance1.

