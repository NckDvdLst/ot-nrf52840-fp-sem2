# CPaceOQUAKE for Commissioning in Openthread - Setup Documentation
## Flashing (Modified) Openthread on nRF52840
- Install ARM GNU Toolchain 
    - https://learn.arm.com/install-guides/gcc/arm-gnu/
    - https://developer.arm.com/-/media/Files/downloads/gnu/15.2.rel1/binrel/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-eabi.tar.xz
- Clone and setup repository
    - ```git clone https://github.com/NckDvdLst/ot-nrf52840-fp-sem2.git```
    - ```git submodule update --init --recursive```
    - ```cd ot-nrf52840-fp-sem2```
    - ```./script/bootstrap```
    - Switch the mbedTLS submodule to the desired branch
        - cpace-integration
        - oquake-integration
        - cpaceoquake-integration
- Install nRF Util
    - https://www.nordicsemi.com/Products/Development-tools/nRF-Util
- Set the dongle to DFU-mode (Press the small button running along the length of the board — not the larger white one next to it)
- ```sudo nrfutil nrf5sdk-tools dfu usb-serial --package app_dfu.zip --port /dev/ttyACM0```
    - Port name can be different

## Running Openthread Commissioning Between Two Dongles (Manually)
- Flash Openthread on two dongles
- Set up Commissioner on one dongle
    - ```sudo screen /dev/ttyACM0```
    - ```dataset init new```
    - ```dataset``` -> copy PAN ID
    - ```dataset commit active```
    - ```ifconfig up```
    - ```thread start```
    - ```commissioner start```
    - ```commissioner joiner add * <joiner-credential>``` Joiner credential can be J01NME, for example
- Start Joiner on the other dongle
    - ```sudo screen /dev/ttyACM0```
    - ```dataset panid <copied-panid>```
    - ```dataset commit active```
    - ```ifconfig up```
    - ```joiner start <joiner-credential>```
- Wait for join success signal

## Running Script-based Benchmark Between Two Dongles
- Flash Openthread on two dongles
- Set up Commissioner on one dongle, like [previously](#running-openthread-commissioning-between-two-dongles-manually) (Script uses J01NME as joiner credential always)
- Start Joiner-Adder-Script
    - ```sudo python joiner_adder.py```
    - Repeatedly adds the joiner on the commissioner so that the other dongle can repeatedly join
- Start Benchmark-Script
    - ```sudo python join_benchmark.py <copied-panid>```
    - Repeatedly joins the network
    - Results are exported into join-times.csv

The scripts use /dev/ttyACM0 as commissioner and /dev/ttyACM1 as joiner by hard coded configuration. Adapt it if necessary.

## Running Benchmark of Algorithmic Costs (w/o Transmission Overhead)
- Go to or clone the Mbed-TL submodule/repository
    - If you cloned the repository independently, you need to place the randombytes.c and randombytes.h from the ot-nrf52840-fp-sem2 repository into ```3rdparty/mlkem/mlkem-native/mlkem/src```.
- Check out the desired branch
    - cpace-cyclecount
    - oquake-cyclecount
    - cpaceoquake-cyclecount
- Build and run the "selftest" module

The results are printed to STDOUT in a CSV format. The other outputs and test cases of selftest are not removed or switched off so you have to either do that or filter the results for the relevant CSV-part.