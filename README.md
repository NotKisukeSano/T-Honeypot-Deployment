# T-Honeypot Deployment

![Main Kibana Dashboard](Screenshots/kibana-dashboard.png)
## Project Overview

This is the documentation of a project that deployed a T-Pot Hive Honeypot on an AWS EC2 instance. This document covers the installation, configuration, network monitoring, KQL filtering, observations and analysis of collected traffic.

I started this project to observe unsolicited network traffic, investigate suspicious connection attempts, and gain hands on experience in network monitoring and threat analysis.

![T-Pot Attack Map](Screenshots/attack-map.png)
### Technologies Used

- T-Pot
- AWS EC2
- Ubuntu Server 26.04
- Kali Linux
- Kibana
- Elasticsearch
- Linux command line

### Project Objectives

- Understand how honeypots can be used to monitor and investigate network activity.
- Configure and manage a cloud-based Linux server.
- Deploy a functional honeypot in a cloud environment.
- Monitor unsolicited network traffic.
- Analyse source IPs, destination ports and protocols.
- Investigate observed activity using Kibana.
- Filter activity using Kibana Query Language (KQL) 
- Document findings and security observations.

## T-Pot
T-Pot is an open-source, multi-honeypot platform available on GitHub. It uses multiple honeypot technologies and security tools to simulate vulnerable services, attract unsolicited network traffic, and collect data for analysis. It provides a web-based dashboard to visualise and monitor observed activity.

![T-Pot Dashboard](Screenshots/tpot-dashboard.png)

### What is a honeypot?
A honeypot is a deliberately exposed system designed to attract and monitor activity from potential attackers. It allows security analysts to observe connection attempts and investigate the techniques and services being targeted without exposing a genuine production system.

T-Pot was selected for this project because it combines multiple honeypot services with centralised logging and visualisation tools, making it possible to monitor and investigate network activity through a single centralised platform. 

[Official T-Pot GitHub Repository ↗](https://github.com/telekom-security/tpotce)

## AWS Infrastructure
This honeypot was hosted on an Amazon Web Services (AWS) EC2 instance. I selected Ubuntu Server 26.04 LTS as the operating system and created the instance with the following specifications:

| Configuration | Specification |
| --- | --- |
| Cloud Provider | AWS |
| Service | EC2 |
| Operating System | Ubuntu Server 26.04 LTS |
| Instance Type | t3.xlarge |
| vCPUs | 4 |
| Memory | 16 GiB |
| Storage | 30 GiB |
| Authentication | SSH key pair |

### Screenshots of the creation process:

![AWS Instance Creation](Screenshots/instance-1.png)

![AWS Instance Creation](Screenshots/instance-2.png)
> [!NOTE]
> This instance was configured with 16 GiB of RAM to provide sufficient resources for running T-Pot and its associated services smoothly, though a smaller instance may also be suitable depending on the type of deployment!


### Remote Access
An SSH key pair was generated through AWS to allow secure remote access to the Ubuntu server:

![Creating SSH key pair](Screenshots/key-pairs.png)

I used Oracle VirtualBox to run Kali Linux, which acted as my admin environment. The private SSH key was transferred into the Kali virtual machine using a VirtualBox shared folder, allowing me to connect to the EC2 instance remotely.

### Network Configuration

An AWS Security Group was configured to control inbound network traffic to the instance.

SSH access was restricted to my own public IP address, while the required ports for T-Pot services were configured to allow incoming connections.
> [!WARNING]
> T-Pot exposes honeypot services to the internet. Please ensure your AWS Security Group rules are configured carefully and avoid exposing services that are not required.

![AWS security group inbound rules](Screenshots/inbound-rules.png)

Once T-Pot was installed, I accessed its web interface through the EC2 instance's public IP address using HTTPS via the port 64297.

----- 
### Deployment

I downloaded and installed T-Pot on the Ubuntu server via the Kali Linux command line interface, following the installation and configuration process. 

This installation process involved creating a username and password and selecting the T-Pot version which in this case was Hive. 

Once the installation was complete, the server was restarted and the T-Pot services were initialised.

## T-Pot Analysis

### Kibana Dashboard Overview
The T-Pot Kibana dashboard provides a visual overview of the network activity recorded by the deployed honeypot. It displays information such as recorded attack events, activity across individual honeypot services, destination ports, source IP geolocation and other network information.

During the initial observation period of approximately 24 hours, the dashboard recorded 752 attack events. Cowrie was the most active honeypot, accounting for 472 events, followed by RDPHoneypot with 84 events. This could suggest that SSH-related activity was particularly prominent during this initial observation period.

The dashboard also provides information about destination ports, the geographical distribution of source IP addresses and operating-system fingerprints identified through passive analysis.

![Main Kibana Dashboard](Screenshots/kibana-dashboard.png)

### Username and Password Analysis
Cowrie records login attempts made against its simulated SSH and Telnet services. Kibana provides Tagclouds showing commonly attempted usernames and passwords, allowing patterns in attempted authentication to be examined. In this example, the most commonly used password is 123456 with the most commonly used username being root.

![usernames and passwords](Screenshots/username-passwords.png)

These results can help identify commonly used credentials and provide an insight into the types of login attempts targeting the honeypot.

### KQL Filtering
Kibana Query Language (KQL) can be used to filter the events collected by T-Pot. This makes it easier to investigate specific activity, such as traffic from an individual source IP address, connections to a particular destination port or events associated with a specific honeypot.

For example, KQL can be used to narrow down the results to Cowrie events or exclude traffic originating from a particular IP address when investigating external activity.

The filters allow the collected data to be examined in more detail without changing or blocking the traffic received by the honeypot.

#### KQL Example Queries
The following queries demonstrate how KQL can be used to filter and investigate events.
> [!NOTE]
> The field names used in these queries may vary depending on your Elasticsearch data mappings. Check your available fields in Kibana before running the queries.
  1. Filter by source IP address
  
  View events originating from a specific IP address.
  ```
  src_ip: "192.0.2.10"
  ```
  2. Exclude your public IP address

  Exclude events originating from your own public IP when investigating external traffic.
  ```
  NOT src_ip: "YOUR_PUBLIC_IP"
  ```
  3. Filter for Cowrie events

  Narrow results to activity associated with the Cowrie honeypot.
  ```
  type: "cowrie"
  ```
  4. Filter for SSH traffic

  View events involving destination port 22, commonly used by SSH.
  ```
  dest_port : 22
  ```
  5. Filter for Telnet traffic

  View events involving destination port 23, commonly used by Telnet.
  ```
  dest_port : 23
  ```
  6. Combining multiple filters
  
  Find Cowrie events while excluding traffic originating from your own public IP address.
  ```
  type: "cowrie" AND NOT src_ip: "YOUR_PUBLIC_IP"
  ```

## Conclusion and Lessons Learned

### Lessons Learned
Throughout this project, I developed practical skills and knowledge in these areas:
- Cloud Infrastructure: Experience creating and configuring an AWS EC2 instance, including security groups and SSH access.
- Linux Administration: Used a Kali Linux VM to remotely manage an Ubuntu server through SSH.
- Honeypots: Learned how T-Pot uses multiple honeypot services to attract and record unsolicited network activity.
- Security Monitoring: Used Kibana dashboards to visualise and investigate collected network events.
- Log Analysis: Developed an understanding of how to examine source IP addresses, destination ports and attempted login credentials.
- KQL Filtering: Writing queries to narow down event data and investigate specific activity.
- Network Security: Improved my understanding of exposed services, automated connection attempts and the importance of monitoring network traffic.

### Conclusion
This project successfully deployed a T-Pot honeypot on an AWS EC2 instance to monitor and analyse unsolicited network activity.

During the initial observation period, the honeypot recorded activity across multiple honeypot services, with Cowrie receiving the highest number of recorded events. Using the Kibana dashboard, I was able to examine attempted login credentials, source IP addresses, destination ports and other network activity.

I have also gained practical experience using Kibana Query Language (KQL) to filter collected events and investigate specific types of activity.

Overall, this project provided me with hands-on experience with honeypot deployment, AWS cloud infrastructure, Linux administration and network security monitoring.
