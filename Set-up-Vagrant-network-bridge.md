Using vagrant we can configure the vm to bridge directly to your LAN. This way any device on the LAN can access the running VM. 

1. First find the VirtualBox bridges and names. `VBoxManage list bridgedifs | grep ^Name`
2. In the vagrant file find the line where the current network is configured. It should start / look something like `config.vm.network :private_network, ip: findip()`
3. Replace that line using your bridged connection: `config.vm.network :public_network, :bridge => "en0: Ethernet"`
    a. "en0: Ethernet" could be different for you. It is found in the first step.
4. run: `vagrant reload`
5. SSH into your vm and run `ifconfig`
    a. find the ip that relates to your bridged connection. This should be accessible from any device on the network.