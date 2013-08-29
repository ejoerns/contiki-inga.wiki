= Compilation Settings =

List of settings for compilation that can be passed as preprocessor defines or
as a project-conf file with

    -DPROJECT_CONF_H=filename.h


=== Enable Debugging output ===

    -DDEBUG=1


=== Disable boot screen ===

    -DANNOUNCE_BOOT=0


=== Webserver ===

    -DAVR_WEBSERVER



== Makefile settings ==

=== Rime ===
Default

=== IPv6 ===
Enables IPv6

    UIP_CONF_IPV6=1

or

    -DWITH_UIP6=1


=== DTN ===

    WITH_DTN=1


=== RPL ===
Enables routing protocol

    WITH_RPL=1


=== Slip ===
Enables Slip

    WITH_SLIP=1


=== Profiling ===
Enables profiling

    ENABLE_PROFILING=1



=== File System ===
Use either Coffee or FAT file system

    CFS=coffee/fat


Choose coffee device

    COFFEE_DEVICE=n


- 1 EEPROM (static)
- 2 EEPROM (dynmaic)
- 3 Flash (static)
- 4 Flash (dynamic)
- 5 Flash (external)
- 6 SD card

