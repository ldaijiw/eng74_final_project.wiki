## Monitoring with Netdata

The software we choose to use for monitoring is called Netdata. It's an open-source, real-time monitoring tool used to collect in-depth metrics from the system, hardware, containers (such as docker) and many others. Netdata comes preconfigured and is highly sophisticated, with its infrastructure being available on nearly every platform, from Windows through every Linux distribution as well as Docker and many others. Netdata was designed with system administrators and DevOps engineers in mind.

## Links

- [Official Website](https://www.netdata.cloud)
- [Github Repository](https://github.com/netdata/netdata)

## Features

- Lightweight
- Ease of deployment
- Free
- Central Cloud Monitoring Hub
- Zero configuration
- Infinite Scaling
- No maintenance
- Extremely multi-platform
- Integrates into many notification platforms

## Deployment

Deployment of Netdata is extremely simple. All you need is a terminal and `curl` available to run a shell script that will determine your operating system and deploy the entire infrastructure for you.

```bash
bash <(curl -Ss https://my-netdata.io/kickstart.sh)
```

After Netdata has been deployed its already available on `<machine_ip>:19999` address. **It's recommended that Netdata is installed first before any other package as Netdata can override system configuration files.** To make use of the central monitoring hub, we need to run an additional command. Firsly, we need to register an account with Netdata for free, and create a "WarRoom". This WarRoom will be used as the main group for our infrastructure and where our nodes will be available to view. There is no limit on the amount of WarRooms we create, however we want to ensure that we group the nodes via their functionality so it's easy to monitor each cluster later. After we create our WarRoom we will have a custom shell script to run on our nodes, which will add the node to our hub. The command usually follows this template:

```bash
sudo netdata-claim.sh -token=TOKEN -rooms=ROOM1,ROOM2 -url=https://app.netdata.cloud
```

After running the above command, we should see our node added to the hub, with thousands of monitoring options available for each node. We can also create "Dashboards", these allows us to monitor specific nodes and specific information about the node. Since in our project we monitored the CPU and RAM usage of the app instance, our custom dashboard showed us that information for each app instance. With the Load Balancing in place we could see new app instances being added to the hub and consequently onto our dashboard making monitoring of the application nodes extremely easy. For this project we only used some of the functionality of Netdata, however there are many features being implemented everyday so any DevOps engineer looking to monitor their infrastructure will definitely find this tool useful.

</br>

Full NetData Documentation available [HERE](https://learn.netdata.cloud/docs)
