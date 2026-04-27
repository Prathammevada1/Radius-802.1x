# Radius-802.1x
# RADIUS and 802.1X Authentication Lab

This project demonstrates a basic understanding of **RADIUS authentication** and **802.1X port-based access control** using a simulated network environment in **GNS3**. Packet captures were also analyzed using **Wireshark** to understand the authentication flow.

## Project Overview

The goal of this lab was to understand how 802.1X authentication works between a client device, a network access device, and a RADIUS server.

802.1X is used to control access to a network port. Before a device is allowed to send normal network traffic, it must first authenticate successfully. The RADIUS server is responsible for checking the user credentials and telling the network device whether access should be allowed or denied.

## Lab Tools Used

- GNS3
- Wireshark
- Cisco switch/router images
- FreeRADIUS
- Linux client/server
- Basic networking tools such as ping, telnet, and tcpdump

## Main Concepts Covered

- RADIUS authentication
- 802.1X port-based authentication
- Supplicant, Authenticator, and Authentication Server roles
- EAPOL packet exchange
- RADIUS Access-Request and Access-Accept messages
- Basic packet analysis using Wireshark

## 802.1X Components

### Supplicant

The supplicant is the end device that wants to connect to the network.

Example:

- PC
- Laptop
- Linux client

### Authenticator

The authenticator is the network device that controls access to the network.

Example:

- Switch
- Wireless Access Point

The authenticator does not directly verify the username and password. It forwards the authentication request to the RADIUS server.

### Authentication Server

The authentication server checks the user credentials.

Example:

- FreeRADIUS server
- Cisco ISE

If the credentials are correct, the server sends an accept message. If they are incorrect, it sends a reject message.

## Basic Authentication Flow

1. The client connects to the switch port.
2. The switch blocks normal traffic from the client.
3. The client starts 802.1X authentication using EAPOL.
4. The switch forwards the authentication information to the RADIUS server.
5. The RADIUS server checks the credentials.
6. If authentication succeeds, the switch allows the client to access the network.
7. If authentication fails, the switch keeps the port blocked or places it in a restricted VLAN.

## RADIUS Packet Flow

Basic RADIUS messages seen in the lab:

```text
Client/Supplicant  --->  Switch/Authenticator  --->  RADIUS Server
        EAPOL                 RADIUS Access-Request

RADIUS Server      --->  Switch/Authenticator  --->  Client/Supplicant
        Access-Accept / Access-Reject
