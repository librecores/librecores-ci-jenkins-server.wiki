# What do we need?

https://github.com/optimsoc/

* How to make Vivado available?
** No suitable distribution options for Docker
** We want users to install Vivado on their own and to attach via something like Docker Volume
** ? Integration with Custom Tools Plugin

* Build flow:
 * https://github.com/optimsoc/sources/blob/master/.travis.yml
 * Example for FuseSoC: https://github.com/optimsoc/sources/blob/master/examples/fpga/nexys4ddr/compute_tile/compute_tile_nexys4ddr.core
 * FuseSoC is a patched version, need to address it

Added value:
* Get runs on FPGAs 
* Reporting. 
 * Currently no standard outputs, but we could use Log Parser Plugin
 * Phillip would be interested to get reporting in Jenkins. JUnit is a bit complex, TAP could be a workaround: http://testanything.org/ 