# Index

# Teori

## Switching
### Packet Switching (Connectionless)
Packet switching er en metode på å grupere data overført på et digitalt netverk in i packets som består av en header og en payload

Fordeler:
- Er mer effektivt enn circuit switching
- Data-Packetsene kan finne destinasjonen uten å bruke en dedikert kanal
- Reduserer tapet at data-packets siden packet-switching tillater å gjennsende packets
- Mere cost-effective siden det ikke er et behov for dedikerte kanaler

Ulemper:
- Ikke ideel for applikasjoner som er i konstant bruk, f.eks. 'High volume voice calls'
- Høyt-volum nettverk kan miste data-packets når det stor pågang; de packetene kan ikke bli gjennsendt.
- Det er et mangel for sikkerhets-protokoller for data-packets under en overførsel.

### Circuit Switching (Connection-oriented)
Network switching er en metode å implementere telekommunikasjon på hvor to nettverks noder etablerer en dedikert kommunikasjons-kanal (circuit) gjennom nettverket før nodene kan kommunisere

Fordeler:
- Minsker delayen brukerne opplever før og under en overføring
- Overføringen vil bli gjort med reservert bandwidth og en dedikert kanal
- Packets er alltids levert i riktig rekkefølge

Ulemper:
- Er bare bra for Voice-communication
- Bruker ikke ressurser effektivt
- Dedikerte kanaler for circuit switching er utilgjengelig for andre å bruke
- Koster mer å ha dedikerte kanaler som kun kan brukes av en

## Complement systems
### Ones' complement system
An N-bit ones' complement system can represent integers in the range -(2^(N-1) - 1) to 2^(N-1) - 1

## Forbindelser
### TCP

- Fordindelses orientert


### UDP
UDP er en forbindelse som ikke krever en 'handshake'. UDP tollererer også et visst antall packet-loss før det feiler.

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
## N-bit ones complement system
* An N-bit ones' complement system can only represent integers in the range -k to k, where k is computed using N. 
* Formelen er (2^N-1)-1
* Antall tall som kan representeres med N bit er 2^N