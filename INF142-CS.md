# Index

# Teori

## Forbindelser

### TCP

- Fordindelses orientert

### UDP

## Layers

### Application Layer

Application laget inneholder nettverksapplikasjonene

Applikasjonslaget inneholder protokollene:

- HTTP
- SMTP
- DNS

### Transport Layer

Transport laget transporterer applikasjon-lag meldinger mellom applikasjons-endepunkter

Transport laget inneholder protokollene:

- TCP
- UDP

### Network Layer

Network layeret flytter nettverks-lag pakker fra Host A til Host B.

Network Layer inneholder protokollene:

- IP
- Routing protokoller

### Link Layer

Link laget flytter pakker gjennom linker, altså node til node.

### Physical Layer

Physical laget flytter enkelte "bits" fra node til node

## Protokoller

### IP

Ip er et 'beste innsats leveringssystem' og har ikke pålitelig datalevering

## Delay
### Processing Delay
* Tiden som kreves for å undersøke pakkens "header", hvor man skal vidresende pakket etc.
* I høy hastighest rutere tar prossesringen bare mikrosekunder (denne blir ofte ignorert)

### Queuing Delay
* Tiden som pakken bruker i køen
* Mikrosekunder til millisekunder
* Funksjon av pågangen

### Propagation Delay
* Tiden det tar for en bit å propegate gjennom linken
* Avhenger av avstanden mellom rutere og "propagation" fart til linken [2*10^8m/sec, 3*10^8m/sec]
* prop = d/s 
* d = distance, s = propagation speed 

### Tramsmission Delay
* Tiden som kreves for å dytte alle bitsene til pakken innpå linken
* mikrosekunder til millisekunder
* trans = L/R
* R = transmission rate(bits/sek), L = number of bits 
### Total Nodal Delay
* nodal = proc + queue + trans + prop

# Koding

## Server/Client

### Server

```
from socket import create_server

sock = create_server(('localhost', 5550))
```

### Client

```
from socket import create_connection

sock = create_connection(('localhost', 5550))
```

# Utregninger
### N-bit ones complement system