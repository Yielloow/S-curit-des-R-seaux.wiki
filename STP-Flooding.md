# STP Flooding

Ce TP explore l'exploitation du protocole STP (Spanning Tree Protocol) pour créer des boucles ou prendre le rôle root, menant à un MITM ou DoS. STP est actif par défaut sur Cisco switches. Utilisez Yersinia sur RED-01 (attaquant) pour l'attaque. Assumez Ubuntu pour RED-01 (comme Kali pour bridge config).

## Prérequis

Installez outils sur RED-01 :
`sudo apt update`
`sudo apt install yersinia wireshark tcpdump net-tools bridge-utils`

### SW-01 (Switch IOSvL2)

enable
configure terminal
interface vlan 1
ip address 10.1.0.241 255.255.255.0
no shutdown
exit
ip default-gateway 10.1.0.254
interface GigabitEthernet0/1  # Vers IT-01
no shutdown
interface GigabitEthernet0/2  # Vers RED-01 eth0
no shutdown
interface GigabitEthernet0/3  # Vers SW-02 G0/1
no shutdown
interface GigabitEthernet3/3  # Vers RT-01
no shutdown
exit
end
write memory

### SW-02 (Switch IOSvL2)
enable
configure terminal
interface vlan 1
ip address 10.1.0.242 255.255.255.0
no shutdown
exit
ip default-gateway 10.1.0.254
interface GigabitEthernet0/1  # Vers SW-01 G0/3
no shutdown
interface GigabitEthernet0/2  # Vers RED-01 eth1
no shutdown
interface GigabitEthernet3/3  # Optionnel si plus de connexions
no shutdown
exit
end
write memory

## RT-01 (Routeur IOSv)
Même config que précédente (IP 10.1.0.254, DHCP 51-99, NAT).

## IT-01 (Ubuntu)
Même config statique 10.1.0.1/24.

## RED-01 (Ubuntu - Attaquant)
Config statique sur br0 (après bridge, étape 3).

## Topologie
IT-01 (eth0) ── SW-01 (Gi0/1)
RED-01 (eth0) ── SW-01 (Gi0/2)
RED-01 (eth1) ── SW-02 (Gi0/2)
SW-01 (Gi0/3) ── SW-02 (Gi0/1)
SW-01 (Gi3/3) ── RT-01 (F0/0)
RT-01 (F0/1) ── Internet

***
## Étapes
