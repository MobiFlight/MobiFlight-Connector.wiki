### PMDG 737-600 List of Events that require use of FSUIPC7

Please be aware that not all outputs are available through Simconnect for the PMDG 737.
This list contains the known events that will not work using Simconnect and require using FSUIPC7 which supports the PMDG SDK for MSFS2020.  Please refer to the FSUIPC7 documentation for details on the offsets.

In order to use FSUIPC7 with PMDG 737-600, you must activate PMDG SDK data broadcast by modifying the 737options.ini file.

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/86563553/6c1b2a39-3575-479f-86cf-38c0229c9fdc)

1. Overhead Electrical panel Meter Display top line: Offset 0x64BC char(13) 

2. Overhead Electrical panel meter display bottom line: Offset 0x64C9 char(13)

3. MCP VS Display: Offset 0x65D0 int(2)

4. Pressurzation system FLT ALT display: Offset 0x656C

5. Pressurization system LAND ALT display: Offset 0x6572


