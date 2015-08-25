# Network setups

## Bob

## Betty

## Linda

## Lucie

# Changes for LAMoR

## Bob 
* created users
* removed `http_proxy` from `/etc/environment`, `.bashrc`, and in the GUI

## Lucie
* installed `openssh-server` on side-PC
* installed dnsmasq
* set up routed network 


# Overall setup 
(not all need to be done on all machines, some are set up already)

* create user `lamor` and `lamor-admin`
* connect to `doranet`
* enable ip forward for internal PCs: https://gist.github.com/marc-hanheide/4773a963f5f99c6b66d0 (needs to be either `wlan0` or `wlan1` depending on robot)
* put all hosts in all `/etc/hosts`
* generate ssh keys for lamor and lamor-admin users (`ssh-keygen -t rsa`), and transfer them between machines: `ssh-add`, then `ssh-copy-id`
* enable dnsmasq with non-dhcp config: https://gist.github.com/marc-hanheide/4b07d3963ad2031e2696
* enable ip-forwarding in `/etc/sysctl.conf`
* setup NFS for `lamor` user only: https://gist.github.com/marc-hanheide/ad621dd978c0a8b7bc43
* create VPN setup for `lamor` user: https://github.com/strands-project/strands_management/wiki/Robot-VPN-to-connect-from-Desktop-PCs-and-Laptops
* put env variables in `lamor`'s `.bashrc`