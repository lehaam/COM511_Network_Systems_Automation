[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 4

## Topics covered

*PXE Boot and NFS*

PXE (Preboot Execution Environment) lets a computer boot over the network instead of from a local disk. The client sends a DHCP request, receives an IP address plus the location of a boot file, downloads that file over TFTP, and starts an installer or operating system from there. NFS (Network File System) lets machines mount a directory that lives on a remote server as though it were local, so installation files, images or home directories can be shared from one place.

In this lab a Vagrant-built Ubuntu VM (`pxe_server`) was provisioned as the PXE server, with `isc-dhcp-server` installed to hand out addresses and boot instructions to clients.

## Personal Notes and research following this session

**How this is used in a real working environment:** Data centres and IT departments use PXE with NFS to install or re-image dozens or hundreds of machines without touching each one, which makes rollouts faster, repeatable and consistent.

https://learn.microsoft.com/en-us/troubleshoot/mem/configmgr/os-deployment/understand-pxe-boot

## Exercises and results

![Vagrant provisioning the PXE server and installing isc-dhcp-server](images/s4-pxe-server-provisioning.png)

*Vagrant provisioning the `pxe_server` VM and installing the DHCP server package.*

## Summary of learning

I learned how a machine can be installed or booted entirely over the network: DHCP supplies an address and boot instructions, and a server provides the files, with NFS used to share them. Setting up the Vagrant VM showed me how a PXE server is provisioned as code. The provisioning output also ended with a `cp` error for a missing config file, which showed me how important it is to check provisioning logs for failures rather than assuming everything worked.
