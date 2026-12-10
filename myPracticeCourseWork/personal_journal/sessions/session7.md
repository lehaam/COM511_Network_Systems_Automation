[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 7

## Topics covered

*OpenNMS and Ansible Semaphore*

**OpenNMS** is an open-source network monitoring platform. It discovers devices on a network, then polls them for availability and performance using protocols such as ICMP (ping) and SNMP, and raises alarms and outages when something goes wrong. Discovery is controlled by IP ranges, and a *minion* can be deployed in a remote network segment (a "location") to monitor devices the main server cannot reach directly.

**Ansible Semaphore** is a web interface for running Ansible. Ansible automates configuration of servers using playbooks written in YAML, and Semaphore adds a friendly UI, stored inventories, access control and a history of every run.

In this lab, OpenNMS Horizon was set up with two discovery ranges (one on the default location and one assigned to `minion1-location`), and connectivity from the minion to the monitored SNMP containers was checked with ping. The dashboard confirmed the discovered nodes were healthy.

## Personal Notes and research following this session

**How this is used in a real working environment:** Network and operations teams rely on monitoring to spot failures before users do, and on automation to apply the same configuration safely across many servers. Together they reduce downtime and manual work.

https://avendis.com/en/services-solutions/application/opennms/
https://blog.alphabravo.io/the-ultimate-command-center-managing-terraform-and-ansible-with-semaphore-ui/

## Exercises and results

![OpenNMS include ranges for discovery](images/s7-opennms-include-ranges.png)

*Discovery include ranges, with the second range assigned to the minion location.*

![List of discovered IP addresses and node names](images/s7-opennms-discovered-nodes.png)

*Hosts and nodes found within those ranges.*

![Pinging the SNMP hosts on the minion's subnet](images/s7-ping-minion-subnet.png)

*Testing connectivity to `netsnmp_2_1` and `netsnmp_2_2` on the 172.20.2.0 subnet.*

![Pinging a host on the local subnet](images/s7-ping-own-subnet.png)

*Testing connectivity to `netsnmp_1_1` on the 172.20.0.0 subnet.*

![OpenNMS Horizon dashboard showing no pending problems](images/s7-opennms-dashboard.png)

*The OpenNMS dashboard showing nodes in a normal state with 100% availability.*

## Summary of learning

I learned how OpenNMS discovers and monitors devices using IP ranges, and how a minion extends monitoring into network segments the main server cannot reach. Pinging the SNMP hosts on each subnet helped me confirm connectivity before relying on monitoring. I also learned what Ansible Semaphore adds to Ansible: a central web interface for running playbooks, with stored inventories and run history.
