1. **Q: I cannot request a p2 or p3 instance in the US-east-1 region to run this AMI.**\
  A: EC2 has limits on the number of instances for each type of instance and spot instances. Please check your limits following the instruction [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html).

2. **Q: I started the service by `docker-compose up` but cannot access the webpages.**\
  A: Please make sure that you have made ports 8081 and 8082 accessible in the Security Group of your instance. In addition, please use the public IP of your instance with ports 8081 and 8082 for access.

3. **Q: I successfully launched NeuroNLP in the browser, but when querying, a message saying "NLP server not available", or "NeuroArch server not available".**\
  A: Please check in the log to see if all backend server is online (details are in the main README file). If any of the server is not on, please restart the service, in another terminal, by `docker-compose restart [SERVICE...]`.

4. **Q: Nothing happened after I typed in the first query.**\
  A: Please wait for a few minutes for the first query to return a result. Subsequent queries should take only a few seconds.