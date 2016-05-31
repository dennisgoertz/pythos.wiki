# Task list

- Integrate a function (app?) for creating/storing firewall rules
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
- Consider layer 2 communication in process_packet()