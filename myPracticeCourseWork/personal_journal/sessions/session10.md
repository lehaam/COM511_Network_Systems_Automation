[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 10

## Topics covered

*Basic GNS3*

GNS3 (Graphical Network Simulator-3) is a network emulator. It lets you build a virtual network by dragging routers, switches, firewalls and hosts onto a canvas and wiring them together. It runs real device software rather than simplified models, so configuration and behaviour match real equipment. Topologies can be started, stopped and captured with Wireshark for troubleshooting.

In this lab a small topology was built with a Cisco router (`R1`), a switch (`Switch1`) and a `NetworkAutomation-1` container acting as the management host. The steps were:

1. **Build and address the network.** The three devices were connected and given addresses on the 192.168.10.0/24 subnet (the router on 192.168.10.1, the automation container on 192.168.10.2).
2. **Verify connectivity.** Ping tests were run in both directions between the router and the container, with 100% success.
3. **Enable SSH on the router.** `show ip ssh` confirmed SSH version 2.0 was running, which is what Ansible uses to log in to the device.
4. **Automate a configuration change with Ansible.** An inventory (`hosts`), an `ansible.cfg` and a playbook (`cisco.yml`) were written on the container. The playbook used the `ios_config` module to apply `no ip http server` to the router.
5. **Check the result.** `show run | include ip http` was run before and after the playbook. Before, the HTTP server was enabled. After, it was disabled. The playbook recap reported `changed=1` and no failures.

## Personal Notes and research following this session

**How this is used in a real working environment:** Engineers use GNS3 to design and test changes before they touch live equipment, to rehearse certification labs, and to reproduce faults safely. The Ansible step shows a common pattern: test an automated change in a simulated network first, then run the same playbook across real routers and switches. Doing it this way applies a hardening change like disabling an unused HTTP server consistently on every device, without logging in to each one by hand.

*Add your own research and links to examples here.*

## Exercises and results

**Topology and connectivity**

![GNS3 topology with R1, Switch1 and NetworkAutomation-1](images/s10-gns3-topology.png)

*The GNS3 topology: router, switch and the network automation container, all running.*

![ifconfig output on the automation container showing 192.168.10.2](images/s10-automation-container-ip.png)

*The automation container's interface, addressed as 192.168.10.2.*

![Ping from R1 to 192.168.10.2 with 100 percent success](images/s10-router-ping-container.png)

*Ping from the router to the container.*

![Ping from the container to 192.168.10.1 with 0 percent packet loss](images/s10-container-ping-router.png)

*Ping from the container to the router.*

**SSH and Ansible automation**

![show ip ssh output on R1](images/s10-router-ssh-enabled.png)

*SSH version 2.0 enabled on the router.*

![Contents of the Ansible hosts file, ansible.cfg and cisco.yml playbook](images/s10-ansible-inventory-config-playbook.png)

*The Ansible inventory, configuration and playbook.*

![show run on R1 before the playbook showing ip http server enabled](images/s10-router-http-before.png)

*Before: the router's HTTP server is enabled.*

![ansible-playbook run with changed=1 and failed=0](images/s10-ansible-playbook-run.png)

*Running the playbook: the task reports `changed` for `router1` with no failures.*

![show run on R1 after the playbook showing no ip http server](images/s10-router-http-after.png)

*After: the HTTP server has been disabled by the playbook.*

**Troubleshooting**

![GNS3 errors: Docker timeout when creating NetworkAutomation nodes](images/s10-gns3-docker-timeout-errors.png)

*An earlier attempt where GNS3 failed to create the automation containers with Docker timeout errors while the GNS3 VM was at 100% CPU..*

## Summary of learning

I learned how GNS3 lets me build and test a network without physical hardware, and how a management container can automate changes on a router. Pinging between the devices and enabling SSH confirmed the basics worked, and the Ansible playbook showed how one task can change a device's configuration reliably. Comparing `show run` before and after gave clear proof the change had been applied. I also ran into Docker timeout errors when creating nodes in GNS3, which showed me how resource limits on the GNS3 VM can affect a lab.
