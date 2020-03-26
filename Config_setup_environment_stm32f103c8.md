## Install STM32Cube
 ### [Link download!](https://www.st.com/en/development-tools/stm32cubemx.html#get-software)
## Install STLINK - driver
 ### [Link download!](https://www.st.com/en/development-tools/stsw-link009.html)
## Thiết lập môi trường linux
 ### Install complier
 >* Sudo apt-get update -y
 >* Sudo apt-get install -y gcc-arm-none-eabi
 ### Install St-link
 >* sudo apt-get install git make cmake libusb-1.0-0-dev
 >* sudo apt-get install gcc build-essential
 >* mkdir stm32
 >* cd stm32
 >* git clone https://github.com/texane/stlink
 >* cd stlink
 >* cmake .
 >* make