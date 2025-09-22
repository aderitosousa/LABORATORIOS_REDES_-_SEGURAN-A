
\#-Triade CIA(Disponibilidade, integridade, confidencialidade)



todas as senhas no lab: labcisco123/ciscolab123

username: aderito; pass: labcisco123

domínio: labcisco.com

###### 1\. Fundamentos de Segurança (sempre primeiro)

-auto secure

-Senhas seguras

 	\*security passwords min-length 10

 	\*login block-for <tempo> attempts <n> within <tempo>

 	\*service password-encryption

 	\*enable secret

-Banner motd

-SSH + ACL(apenas a vlan70 pode acessar ssh) nas VTY (sem Telnet)


###### 2\. Segurança de Camada 2 (Switching)

-Mudar VLAN nativa para uma VLAN não usada(99)

-Desativar VLAN 1 (não usar para nada)

-Root Guard

-Nonegotiate em trunks estáticos

-Desativar portas não utilizadas (shutdown, description "Unused")

-Colocar description nas interfaces dos switches e roteadores

-Port Security (limite de MACs, violation mode)

-PortFast + BPDU Guard em portas de acesso


###### 3\. Proteções contra ataques de rede (L2 → L3)

-DHCP Snooping

-Dynamic ARP Inspection (DAI)

-IP Source Guard (IPSG)



###### 4\. Segurança de Protocolos de Roteamento

-Autenticação OSPF (MD5, pois o SHA não esta disponível nos switchs layer 3 no PacketTracert) em todos os vizinhos


###### 5\. Segurança de Tráfego / Controle de Fluxo

-Zone-Based Firewall (ZPF)(Não coloquei pois não tem uma estrutura bem planejada para isso)

-VPN IPSEC(entre o main(rede 192.168.0.0/255.255.0.0 e o branch(172.16.200.0/255.255.255.0)

-Cisco ASA(Não coloquei pois não tem uma estrutura bem planejada para isso)




###### 6\. Segurança de Endpoints / Acesso de Usuários

-Autenticação 802.1X (port-based NAC, controle de acesso a rede baseado em porta), não funciona no packettracert

-AAA centralizado (RADIUS/TACACS+), não funciona no packettracert.

