# Index

# Teori
## Delay
### Processing Delay
* Tiden som kreves for å undersøke pakkens "header", hvor man skal vidresende pakket etc.
* I høy hastighest rutere tar prossesringen bare mikrosekunder (denne blir ofte ignorert)

### Queuing Delay
* Tiden som pakken bruker i køen
* Mikrosekunder til milliseknuder
* Funksjon av pågangen

### Propagation Delay
* Tiden det tar for en bit å propegate gjennom linken
* Avhenger av avstanden mellom rutere og "propagation" fart til linken [2*10^8m/sec, 3*10^8m/sec]
* prop = d/s 
* d = distance, s = propagation speed 

### Tramsmission Delay

### Total Nodal Delay

# Koding

## Server/Client

### Server

`from socket import create_server`

`sock = create_server(('localhost', 5550))`

### Client

`from socket import create_connection`

`sock = create_connection(('localhost', 5550))`

# Utregninger