# Installation 

## MSP430 GCC

    sudo apt-get install patch ncurses-dev build-essential bison flex libgmp3-dev libmpfr-dev libmpc-dev texinfo zlib1g-dev libusb-dev libreadline6-dev
    git clone https://github.com/jlhonora/mspgcc-install.git
    cd mspgcc-install  
    git checkout 20120911
    ./install-all
    echo "export PATH=/usr/local/msp430/bin:/usr/local/msp430/lib:/usr/local/msp430/include:$PATH" | sudo tee --append ~/.bashrc
    cd mspgcc-20120911/msp430-libc-20120716/src
    sudo make PREFIX=/usr/local/msp430
    sudo PATH=$PATH make PREFIX=/usr/local/msp430 install
    
    


## Java compiler
    sudo apt-get install openjdk-7-jdk
    echo "export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-i386" >> /home/$USER/.bashrc