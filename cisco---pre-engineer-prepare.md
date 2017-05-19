ip tftp source-interface GigabitEthernet0


pre-engineer prapare 



!---mangement port config
!--cisco4331
interface GigabitEthernet0
 description OOB mgmt
 vrf forwarding Mgmt-intf
 ip address 10.x.x.x 255.255.255.0
 negotiation auto

!---enable remove access

line vty 0 4
 session-timeout 15 
 exec-timeout 30 0
 transport input telnet ssh
 transport output telnet ssh

username xxx privilege 15 secret xxx

aaa new-model  #  the priority order aaa , vty password


ip tftp source-interface GigabitEthernet0