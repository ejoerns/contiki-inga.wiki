1. Start new Cooja simulation
2. Create new _inga_ mote with border router code (`examples/ipv6/rpl-border-router/border-router.c`)
3. Start Serial Socket Server plugin
4. Start simulation
5. Connect with tunslip6 tool (`tools/tunslip6`)

       sudo ./tunslip6 -v3 -a 127.0.0.1 aaaa::1/64

6. Open the border router HTML interface with a webbrowser (IP should be `[aaaa::200:0:0:1]`).
