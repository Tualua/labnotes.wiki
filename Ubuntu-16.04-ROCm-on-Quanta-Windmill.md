    echo "options mei-me disable_msi=1" | sudo tee /etc/modprobe.d/mei-me.conf

**Reboot (it will freeze, power cycle server)**

    sudo apt update
    sudo add-apt-repository ppa:ondrej/php
    sudo apt-get update
    sudo apt install libssl-dev
    wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.18.20/linux-headers-4.18.20-041820_4.18.20-041820.201812030624_all.deb
    wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.18.20/linux-headers-4.18.20-041820-lowlatency_4.18.20-041820.201812030624_amd64.deb
    wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.18.20/linux-image-unsigned-4.18.20-041820-lowlatency_4.18.20-041820.201812030624_amd64.deb
    wget https://kernel.ubuntu.com/~kernel-ppa/mainline/v4.18.20/linux-modules-4.18.20-041820-lowlatency_4.18.20-041820.201812030624_amd64.deb
    sudo dpkg -i *.deb

**Reboot (it will freeze, powercycle server)**

    sudo apt install libnuma-dev
    wget -qO - http://repo.radeon.com/rocm/apt/debian/rocm.gpg.key | sudo apt-key add -
    echo 'deb [arch=amd64] http://repo.radeon.com/rocm/apt/debian/ xenial main' | sudo tee /etc/apt/sources.list.d/rocm.list
    sudo apt update
    sudo apt install rocm-dkms
    sudo usermod -a -G video $LOGNAME
    echo 'ADD_EXTRA_GROUPS=1' | sudo tee -a /etc/adduser.conf
    echo 'EXTRA_GROUPS=video' | sudo tee -a /etc/adduser.conf

**Reboot**

**Check**

    sudo dmesg | grep -i kfd

**Output should be similar to**

    [    3.555486] kfd kfd: Allocated 3969056 bytes on gart
    [    3.562685] kfd kfd: added device 1002:699f