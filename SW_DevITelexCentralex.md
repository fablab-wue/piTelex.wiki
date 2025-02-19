# Module "ITelexCentralex" 

## **(BETA, branch "testing" only)**

## System

| System | Comments |
| --- | --- |
| RPi | BETA
| PC Linux | BETA
| PC Windows | BETA
| Mac | ?

## Preconditions
>[!IMPORTANT]
>It is essential that your I-telex station has an entry in the TNS **and** that your address mode is **Dynamic IP**. See [SW_DevITelex](SW_DevITelex) for details.

## Config File Parameters

| Option | Default | type / range | Description |
|:----------|:--------|:-------------|:------------|
|centralex|false|true/false| if true, use the centralex protocol 
|centralex\_srv|"tlnserv2.teleprinter.net"|string|FQDN or IP-Address of centralex server 
|centralex\_port|49491|pos. integer|TCP port number of centralex service

## Description
This module enables your i-telex station to receive incoming calls from the internet even when your station misses a valid IPv4 address.
It is part of the I-Telex Server and its configuration options go into the I-Telex section of the configuration file.



With centralex enabled (`"centralex": true`), your I-telex station opens and holds an outgoing connection to a centralex server. This server is equipped with an IPv4 address (required by I-Telex) and acts as a relay station. Incoming connections destined at your station will via TNS be redirected to the centralex server, which in turn forwards everything to your station over the formerly established TCP connection between your station and the centralex server. 

>[!NOTE]
>Since Centralex does not require an open TCP port for incoming connections, it also eliminates the need for port forwarding on the router, which is otherwise required.
>
> Port numbers specified in the configuration file will be ignored if centralex is enabled.
***

Thanks to Detlef Gerhardt for contributing this fine piece of software.