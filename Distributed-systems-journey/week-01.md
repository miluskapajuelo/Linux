## First steps
* install multipass : **brew install --cask multipass**
* create my Virtual machine: **multipass launch 24.04 --name lab --cpus 2 --memory 4G --disk 20G**
* lab is the name, status is showed: **multipass list**
* start lab: **multipass start lab**
* stop virtual machine: **multipass stop lab**
* create a snapshot(save a safe state): **multipass snapshot lab --name clean-start**
* if the Virtual Machine is broken(restores the VM): **multipass restore lab.clean-start**
