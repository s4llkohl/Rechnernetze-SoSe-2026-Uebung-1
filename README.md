# TokenRingUDP

## Description

This Java project demonstrates the basic usage of the UDP protocol by establishing a
token ring network between multiple nodes. The ring is formed dynamically with a first
node serving as the ring leader. The leader is responsible for sending the first token
the moment a second node connects. Any subsequent node can join the ring by connecting
to the leader or any other node that is already part of the ring. A token is forwarded by a ring node
1 second after receiving it. Every time a node receives a token, it prints a message
to the console including the sequence number, the current size of the ring, and the IP
addresses and port number of all nodes in the ring.

## Usage

The implementation has been compiled against Java 21, although no special features are
used that would prevent it from running on older versions. The `Jackson` package is used
for JSON serialization and deserialization. To ease the process of running the program,
a *fatjar* has been created that includes all dependencies. The jar file `TokenRingUDP.jar`
has been added to the root of the repository.

The ring leader can be started by just running `java -jar TokenRingUDP.jar`. The
leader then prints its IP address and port number to the console. Any subsequent
node can join by running `java -jar TokenRingUDP.jar <ip> <port>` for any `<ip>`
and `<port`> of a node already part of the ring.


## Übung 1 – Majd Abass

### Aufgabe 1: Token Ring lokal

Ich habe das Token-Ring-Programm lokal mit zwei Knoten gestartet.

**Erster Knoten:**
```bash
java -jar TokenRingUDP.jar
```
Ausgabe:

UDP endpoint is (192.168.1.94, 57011)

**Zweiter Knoten:**
```bash
java -jar TokenRingUDP.jar 192.168.1.94 57011
```

Beobachtung:
Ein Ring mit zwei Mitgliedern wurde erfolgreich aufgebaut:

Token: seq=..., #members=2 (192.168.1.94, 57011) (192.168.1.94, 49525)

Der Token wird kontinuierlich weitergegeben und die Sequenznummer erhöht sich.

Ergebnis:
Der Token Ring funktioniert lokal korrekt mit zwei Knoten.

### Aufgabe 2: Teamwork

Da keine weiteren Teilnehmer verfügbar waren, wurde der Token Ring lokal mit mehreren Instanzen getestet.

Stabil erreicht wurde ein Ring mit zwei Knoten:

Token: seq=..., #members=2 (192.168.1.94, 64469) (192.168.1.94, 52922)

Beobachtung:
Der Token wurde zwischen beiden Knoten weitergegeben. Die Ausgabe zeigte die Sequenznummer, die Ringgröße und die IP-Adressen/Ports der beteiligten Knoten.

Probleme:
Es standen keine weiteren echten Teilnehmer zur Verfügung. Ein größerer Ring mit mehreren echten Rechnern konnte daher nicht getestet werden.

Ergebnis:
Ein stabiler Token Ring mit zwei Knoten wurde erfolgreich aufgebaut und dokumentiert.


### Aufgabe 3: Wireshark

Ich habe Wireshark installiert und die Kommunikation des Token-Ring-Programms mitgeschnitten.

Dazu wurden zwei Instanzen des Programms gestartet:

```bash
& "C:\Users\HP\.jdks\temurin-21.0.11\bin\java.exe" -jar TokenRingUDP.jar
```

und:

```bash
& "C:\Users\HP\.jdks\temurin-21.0.11\bin\java.exe" -jar TokenRingUDP.jar 192.168.1.94 60071
```

In Wireshark wurde zunächst folgender Display Filter verwendet:

```text
udp
```

Anschließend wurde ein genauerer Filter mit den verwendeten Ports genutzt:

```text
udp.port == 60071 || udp.port == 54299
```

Beobachtung:
Die Token-Ring-Kommunikation erfolgt über UDP. In Wireshark sind die Nachrichten als UDP-Pakete sichtbar, die zwischen den beiden Ports ausgetauscht werden. Die Pakete wechseln kontinuierlich zwischen den Ports, was die Weitergabe des Tokens zeigt.

Problem:
Zu Beginn war nicht klar, welche Java-Version verwendet werden muss, da ein Fehler aufgrund einer inkompatiblen Version auftrat.

Lösung:
Es wurde die korrekte Java-Version (Java 21) aus IntelliJ verwendet, indem der vollständige Pfad zur Java-Executable angegeben wurde.

Weiteres Problem:
Es war zunächst unklar, welches Netzwerk-Interface in Wireshark verwendet werden muss.

Lösung:
Der "Adapter for loopback traffic capture" wurde verwendet, da der Token Ring lokal auf einem Rechner ausgeführt wurde.

Ergebnis:
Die Token-Ring-Kommunikation konnte erfolgreich mit Wireshark aufgezeichnet und gefiltert werden.
