Due to 6lowpans statefull compression you might need to set prefix preferences to match your needs

Set Edit->Preferences->Protocols->6LoWPAN->Context 0

For most applications you may want to set the _Context 0_ to `aaaa::` as it is the default prefix for Contiki nodes.

### Cooja pcap export

Cooja's _Radio messages_ plugin comes with a 6LoWPAN analyzer that additionally stores .pcap files in the `/tmp` directory. These can be opened in Wireshark to perform deeper analyzations.