# Task list

- Integrate a function (app?) for creating/storing firewall rules -> started by hephestos
- Analyze communication relationships within the networks
- Create a real UI (templates)
- Identify systems
 - IP address alone is no trustworthy indicator!
 - find equal MAC addresses
 - find similar MAC addresses
 - find equal initial TTL
- Discard payload of packets to become faster (in add_packet() function)
- Identify services
-- ports
-- protocols
- Think of a model to store role templates and how to match against the DB
- ~~Consider layer 2 communication in process_packet()~~  done.
- Parse information from captured SNMP responses
- ~~Do not do all information parsing in process_packet() but rather call additional functions for complex parsing operations that can run asynchronously~~  done.
- Run packet parsing asynchronously if that speeds things up