    sudo apt install cpufrequtils
    echo 'GOVERNOR="performance"' | sudo tee /etc/default/cpufrequtils
    sudo systemctl restart cpufrequtils

    sudo apt install libmicrohttpd-dev libssl-dev cmake build-essential libhwloc-dev
    git clone https://github.com/fireice-uk/xmr-stak.git
    mkdir xmr-stak/build
    cd xmr-stak/build
    export OpenCL_ROOT=/opt/rocm/opencl
    cmake -DCUDA_ENABLE=OFF ..
    make install

    sudo cp ./bin/xmr-stak /usr/bin/
    sudo cp ./bin/libxmrstak_opencl_backend.so /usr/lib/

    echo 'vm.nr_hugepages=128'| sudo tee -a /etc/sysctl.conf
    sudo sysctl -p

    echo '*    - memlock 262144' | sudo tee -a /etc/security/limits.d/60-memlock.conf
    echo 'root - memlock 262144' | sudo tee -a /etc/security/limits.d/60-memlock.conf

    sudo useradd miner --shell /bin/false
    sudo usermod miner -aG video
    sudo mkdir /home/miner
    sudo chown -R miner:miner /home/miner

    sudo wget https://raw.githubusercontent.com/Tualua/tools/master/xmr-stak.service -O /lib/systemd/system/xmr-stak.service
    sudo systemctl daemon-reload
    sudo systemctl enable xmr-stak

    sudo mkdir /etc/xmr-stak

    wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb
    sudo dpkg -i packages-microsoft-prod.deb
    sudo apt-get update
    sudo apt-get install -y powershell


