# Voip Cisco

## Config IP

```sh
Router>Enable
Router#configure terminal
Router(config)# interface fa 0/0
Router(config-if)# ip address <ip> <mask>
Router(config-if)# no shut
```


## Configure DHCP

```sh
Router(config)# ip DHCP pool voice
Router(dhcp-config)# network <ip> <mask>
Router(dhcp-config)# default-router <router-ip>
Router(dhcp-config)# option 150 ip <router-ip>
```

## Configure telephony

```sh
Router(config)# telephony-service
Router(config-telephony)# max-dn 5
Router(config-telephony)# max-ephone 5
Router(config-telephony)# ip source-address 10.1.1.1 port 2000
Router(config-telephony)# auto assign 1 to 9
```

## Configure ephone

```sh
Router(config)# ephone-dn <tag>
Router(config-ephone-dn)# number <number>
```

## L'extesion 101 silentieuse

```sh
Router(config)# ephone <tag>
Router(config-ephone)# button 1s1
```

## L'extenssion 101 est monitoré

```sh
Router(config)# ephone <tag>
Router(config-ephone)# button 2m1
```

## Message de bienvenue

```sh
Router(config)# telephony-service
Router(config-telephony)# system message <msg>
```

## Round robin entre 1 et 2

```sh
Router(config)# ephone-hunt 1 peer
Router(config-ephone-hunt)#pilot 200
Router(config-ephone-hunt)#list 101, 102
Router(config-ephone-hunt)#final 101
Router(config-ephone-hunt)#hops 3
Router(config-ephone-hunt)#preference 1
Router(config-ephone-hunt)#timeout 10
Router(config-ephone-hunt)#no-reg
````
