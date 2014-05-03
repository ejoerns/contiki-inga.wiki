Note that node ids must and ip addresses must be adapted to those of the nodes used for testing.


1. Program one inga with the `rpl-border-router` example

        make border-router.upload MOTES=/dev/ingaAE00EIA0

2. Start tunslip6

        sudo ./tunslip6 -v3 -s /dev/ingaAE00EIA0 -B 38400 aaaa::1/64

3. ping to test 

        ping6 aaaa::b4:b8ff:feac:9ca0

4. Access routers webpage to test, e.g. `http://[aaaa::b4:b8ff:feac:9ca0]/`

5. Program other inga(s) with the `simple-udp-rpl` example

        make unicast-sender.upload login MOTES=/dev/ingaAE00EI8Y

6. Refresh browser until route to new node(s) appear

7. Ping new nodes IP(s)

        ping6 aaaa::74:7cff:fe7c:8080