# Cisco IOS / IOS XE — Guia de Bolso

> Referência rápida para roteadores e switches Cisco.  
> Os comandos variam conforme modelo, versão do IOS/IOS XE e recursos licenciados. Ajuste interfaces, VLANs, endereços e senhas antes de executar.

## 1. Modos e ajuda

```text
enable
configure terminal
?
do show running-config
end
disable
```

- `>`: modo EXEC usuário.
- `#`: modo EXEC privilegiado.
- `(config)#`: configuração global.
- `(config-if)#`: configuração de interface.
- `?`: ajuda contextual.
- `Tab`: completa comandos.
- `Ctrl+A` / `Ctrl+E`: início / fim da linha.
- `do`: executa comandos EXEC a partir do modo de configuração.

## 2. Identificação e estado

```text
show version
show inventory
show running-config
show startup-config
show clock
show users
show processes cpu
show memory
show logging
```

## 3. Interfaces

```text
show ip interface brief
show interfaces status
show interfaces
show interfaces counters errors
show running-config interface GigabitEthernet0/1
```

### Configurar interface roteada

```text
configure terminal
interface GigabitEthernet0/1
 description LINK-WAN
 ip address 192.0.2.2 255.255.255.252
 no shutdown
end
```

### Atribuir ou alterar IP estático em uma interface

```text
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
end
```

- `192.168.10.1`: endereço IPv4 da interface.
- `255.255.255.0`: máscara de sub-rede (/24).
- Para alterar a máscara, informe novamente o endereço IP com a nova máscara.
- Em uma porta de switch Layer 3 compatível, execute `no switchport` antes de atribuir o IP, caso ela ainda opere em Layer 2.

### Obter IP automaticamente via DHCP

```text
configure terminal
interface GigabitEthernet0/1
 ip address dhcp
 no shutdown
end
```

### Remover endereço IP

```text
configure terminal
interface GigabitEthernet0/0
 no ip address
end
```

> Alterar ou remover o IP de uma interface de gerenciamento pode interromper o acesso remoto.

### Verificar IP e máscara da interface

```text
show ip interface brief
show ip interface GigabitEthernet0/0
show running-config interface GigabitEthernet0/0
```

### Desabilitar interface

```text
configure terminal
interface GigabitEthernet0/2
 shutdown
end
```

> Em switches Layer 2, portas físicas normalmente operam como switchports. O comando `no switchport` só está disponível em plataformas que suportam interface roteada.

## 4. VLAN e portas de acesso

```text
show vlan brief
show interfaces switchport
show interfaces trunk
```

### Criar VLAN e configurar porta de acesso

```text
configure terminal
vlan 10
 name ADMINISTRACAO
exit
interface GigabitEthernet1/0/10
 description PC-ADMIN
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
end
```

> Use PortFast somente em portas de borda conectadas a dispositivos finais, não em links entre switches.

## 5. Trunk 802.1Q

```text
configure terminal
interface GigabitEthernet1/0/24
 description TRUNK-SWITCH
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
```

Verificação:

```text
show interfaces trunk
show interfaces GigabitEthernet1/0/24 switchport
```

> A sintaxe de encapsulamento e o suporte a trunk variam entre plataformas. Em muitos switches atuais, 802.1Q é o único encapsulamento disponível e não exige `switchport trunk encapsulation dot1q`.

## 6. Endereçamento e roteamento

```text
show ip interface brief
show ip route
show ip route 192.168.10.0
show arp
```

### Configurar DNS do próprio equipamento

```text
configure terminal
ip domain lookup
ip name-server 1.1.1.1 8.8.8.8
ip domain-name exemplo.local
end
```

- `ip name-server`: define os servidores DNS utilizados pelo equipamento.
- `ip domain lookup`: habilita a resolução de nomes.
- `ip domain-name`: define o nome de domínio padrão.
- `no ip domain lookup`: desabilita a resolução DNS.

Verificação:

```text
show hosts
ping example.com
show running-config | include name-server
```

> Em redes Active Directory, utilize os servidores DNS internos quando for necessário resolver nomes do domínio. Para distribuir DNS aos clientes DHCP, utilize `dns-server` dentro do pool DHCP (seção 11).

### IP de gerenciamento e gateway — switch Layer 2

```text
configure terminal
vlan 10
 name ADMINISTRACAO
exit
interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.10.1
end
```

> A VLAN de gerenciamento deve estar ativa e possuir conectividade. `ip default-gateway` é utilizado quando o roteamento IP está desabilitado. Em roteadores e switches com `ip routing` habilitado, utilize uma rota padrão (`ip route 0.0.0.0 0.0.0.0 <next-hop>`).

### Máscaras de sub-rede — referência rápida

| CIDR | Máscara de sub-rede | Wildcard | Hosts utilizáveis* |
|---|---|---|---:|
| /8 | 255.0.0.0 | 0.255.255.255 | 16.777.214 |
| /16 | 255.255.0.0 | 0.0.255.255 | 65.534 |
| /20 | 255.255.240.0 | 0.0.15.255 | 4.094 |
| /21 | 255.255.248.0 | 0.0.7.255 | 2.046 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1.022 |
| /23 | 255.255.254.0 | 0.0.1.255 | 510 |
| /24 | 255.255.255.0 | 0.0.0.255 | 254 |
| /25 | 255.255.255.128 | 0.0.0.127 | 126 |
| /26 | 255.255.255.192 | 0.0.0.63 | 62 |
| /27 | 255.255.255.224 | 0.0.0.31 | 30 |
| /28 | 255.255.255.240 | 0.0.0.15 | 14 |
| /29 | 255.255.255.248 | 0.0.0.7 | 6 |
| /30 | 255.255.255.252 | 0.0.0.3 | 2 |
| /31 | 255.255.255.254 | 0.0.0.1 | 2 |
| /32 | 255.255.255.255 | 0.0.0.0 | 1 |

\* Contagem convencional de hosts IPv4; /31 é utilizado em enlaces ponto a ponto compatíveis e /32 identifica um único endereço.

> O comando `ip address` utiliza máscara de sub-rede decimal, enquanto comandos como `network` do OSPF e ACLs IPv4 normalmente utilizam wildcard. A wildcard é o inverso da máscara de sub-rede.

### Rota estática IPv4

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 192.0.2.1
end
```

### Rota estática para uma rede

```text
ip route 192.168.20.0 255.255.255.0 192.0.2.1
```

## 7. Inter-VLAN routing

### Switch Layer 3 — SVI

```text
configure terminal
ip routing
vlan 10
 name ADMINISTRACAO
interface Vlan10
 description GATEWAY-ADMIN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
end
```

> A SVI pode permanecer down se a VLAN não estiver ativa ou não houver porta operacional associada, conforme a plataforma.

### Roteador — subinterfaces (router-on-a-stick)

```text
configure terminal
interface GigabitEthernet0/0
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
```

## 8. OSPF — exemplo básico de área 0

```text
configure terminal
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.0.2.0 0.0.0.3 area 0
end
```

Verificação:

```text
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
show ip route ospf
```

> O comando `network` usa wildcard mask. O OSPF também pode ser configurado diretamente por interface, dependendo da versão e plataforma.

## 9. ACL IPv4

### ACL padrão nomeada

```text
configure terminal
ip access-list standard GERENCIA
 permit 192.168.10.0 0.0.0.255
 deny any
exit
```

### ACL estendida nomeada

```text
ip access-list extended BLOQUEIA-EXEMPLO
 deny tcp 192.168.10.0 0.0.0.255 any eq 23
 permit ip any any
exit
```

### Aplicar ACL em uma interface

```text
interface GigabitEthernet0/1
 ip access-group BLOQUEIA-EXEMPLO in
```

Verificação:

```text
show access-lists
show ip interface GigabitEthernet0/1
```

> ACLs são avaliadas de cima para baixo e possuem `deny any` implícito no final. Planeje a ordem e o sentido (`in`/`out`) antes de aplicar.

## 10. NAT/PAT — exemplo de saída

```text
configure terminal
access-list 10 permit 192.168.10.0 0.0.0.255

interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside

ip nat inside source list 10 interface GigabitEthernet0/1 overload
end
```

Verificação:

```text
show ip nat translations
show ip nat statistics
```

> O exemplo pressupõe LAN em `GigabitEthernet0/0` e WAN em `GigabitEthernet0/1`. Ajuste interfaces e ACL para sua topologia.

## 11. DHCP Server

```text
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool LAN-10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 1.1.1.1 8.8.8.8
 lease 7
end
```

Verificação:

```text
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

## 12. Spanning Tree

```text
show spanning-tree
show spanning-tree vlan 10
show spanning-tree interface GigabitEthernet1/0/10
```

Exemplo para definir prioridade de root bridge (avalie a topologia antes):

```text
configure terminal
spanning-tree vlan 10 priority 4096
end
```

> Não force eleição de root sem entender os caminhos redundantes. PortFast e BPDU Guard são recursos de borda; aplique conforme a política da rede.

## 13. Port security — exemplo de porta de acesso

```text
configure terminal
interface GigabitEthernet1/0/10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
end
```

Verificação:

```text
show port-security
show port-security interface GigabitEthernet1/0/10
```

> A disponibilidade e o comportamento variam por plataforma. Teste antes de aplicar em portas de produção.

## 14. SSH para administração

Exemplo genérico; use política de senhas e chaves adequada ao ambiente:

```text
configure terminal
hostname SW-ACESSO
ip domain-name exemplo.local
username admin privilege 15 secret SENHA-FORTE-E-UNICA
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
end
```

Verificação:

```text
show ip ssh
show users
```

> Configure uma ACL de gerenciamento nas linhas VTY ou por mecanismo equivalente suportado pela plataforma. Evite Telnet e não use senhas reais em exemplos publicados.

## 15. Backup e salvamento

```text
# Salvar running-config na startup-config
copy running-config startup-config

# Copiar configuração para servidor TFTP (ajuste endereço e nome)
copy running-config tftp:

# Ver configuração salva
show startup-config
```

> Para backup remoto, prefira um método seguro e controlado pela organização. Arquivos de configuração podem conter credenciais, hashes, endereços e dados sensíveis; sanitize antes de versionar no GitHub.

## 16. Diagnóstico rápido

```text
ping 192.168.10.1
traceroute 8.8.8.8
show ip arp
show mac address-table
show interfaces status
show interfaces counters errors
show logging
show processes cpu sorted
show ip route
```

### Checklist de troubleshooting

1. **Camada física:** link, cabo, SFP, PoE, duplex e contadores de erro.
2. **VLAN:** VLAN criada, porta access correta e trunk permitindo a VLAN.
3. **Gateway:** SVI/subinterface ativa e endereço correto.
4. **Camada 3:** tabela de rotas, rota de retorno e ACLs.
5. **Serviços:** DHCP, DNS e NAT.
6. **Redundância:** STP, EtherChannel e protocolos de roteamento.
7. **Equipamento:** CPU, memória e logs.

## 17. Cuidados antes de alterar produção

- Salve e faça backup da configuração atual.
- Registre o estado inicial (`show running-config`, interfaces, VLANs e rotas).
- Tenha acesso alternativo/console para mudanças remotas.
- Confirme o modelo, a versão e o suporte aos comandos.
- Planeje rollback e janela de manutenção.
- Não publique configurações sem remover senhas, chaves, IPs públicos sensíveis e dados de clientes.

## Referências oficiais

- [Cisco Support](https://www.cisco.com/c/en/us/support/index.html)
- [Cisco IOS XE Configuration Guides](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe/series.html)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)
