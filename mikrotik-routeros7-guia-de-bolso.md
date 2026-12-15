# MikroTik RouterOS 7 — Guia de Bolso

> Referência rápida para operação, diagnóstico e configuração em campo.  
> Compatibilidade: RouterOS 7.x. Ajuste nomes de interfaces, endereços, redes e regras antes de executar.

## 1. Acesso e ajuda

```routeros
# Ajuda contextual
?

# Ajuda de um menu
/ip address ?

# Histórico de comandos
/history

# Identidade do equipamento
/system identity print

# Versão, arquitetura e uptime
/system resource print

# Reiniciar ou desligar
/system reboot
/system shutdown
```

## 2. Interfaces

```routeros
# Listar interfaces
/interface print

# Detalhes e estatísticas
/interface ethernet print stats

# Desabilitar / habilitar uma interface
/interface disable ether2
/interface enable ether2

# Alterar nome
/interface set [find default-name=ether2] name=LAN
```

## 3. Endereçamento IP

```routeros
# Listar endereços
/ip address print

# Adicionar IP
/ip address add address=192.168.10.1/24 interface=LAN comment="Gateway LAN"

# Remover um endereço (identifique antes pelo print)
/ip address remove [find address="192.168.10.1/24"]

# Ver vizinhos ARP
/ip arp print
```

## 4. Rotas

```routeros
# Tabela de rotas
/ip route print detail

# Adicionar rota estática IPv4
/ip route add dst-address=0.0.0.0/0 gateway=192.168.1.1 comment="Rota default"

# Consultar rota para um destino
/ip route print detail where dst-address=0.0.0.0/0

# Verificar regras de roteamento
/routing rule print
/routing table print
```

> No RouterOS 7, rotas e tabelas de roteamento usam a estrutura atual de `/ip route`, `/routing table` e `/routing rule`. Para gateways recursivos ou múltiplas tabelas, confira também a resolução do gateway e a tabela associada.

## 5. DHCP Server

```routeros
# Ver servidores, pools e leases
/ip dhcp-server print
/ip pool print
/ip dhcp-server lease print

# Ver detalhes de um lease
/ip dhcp-server lease print detail

# Liberar/renovar lease de um cliente (pelo MAC ou endereço)
/ip dhcp-server lease remove [find mac-address="AA:BB:CC:DD:EE:FF"]

# Exemplo de pool
/ip pool add name=pool-lan ranges=192.168.10.100-192.168.10.200

# Exemplo de rede DHCP
/ip dhcp-server network add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=192.168.10.1
```

> A criação completa de um DHCP Server também exige interface, pool e configuração do servidor. Não execute exemplos isoladamente em produção.

## 6. DNS

```routeros
/ip dns print
/ip dns cache print
/ip dns cache flush

# Exemplo: resolvedores públicos
/ip dns set servers=1.1.1.1,8.8.8.8 allow-remote-requests=no
```

> Habilite `allow-remote-requests=yes` somente quando o roteador deve atender consultas DNS dos clientes. Restrinja o acesso ao serviço às redes confiáveis.

## 7. NAT

```routeros
# Ver regras NAT
/ip firewall nat print

# Exemplo de masquerade para saída WAN
/ip firewall nat add chain=srcnat out-interface=WAN action=masquerade comment="NAT LAN para Internet"

# Exemplo de redirecionamento de porta (ajuste destino e porta)
/ip firewall nat add chain=dstnat in-interface=WAN protocol=tcp dst-port=8443 action=dst-nat to-addresses=192.168.10.10 to-ports=443 comment="Exemplo de port forward"
```

> Um port forward normalmente precisa de regra de firewall em `forward` permitindo o tráfego. Evite publicar serviços administrativos diretamente na Internet.

## 8. Firewall IPv4

```routeros
# Listar filtros e contadores
/ip firewall filter print
/ip firewall filter print stats

# Ver conexões
/ip firewall connection print

# Ver regras RAW
/ip firewall raw print
```

### Modelo básico de proteção do roteador (chain=input)

> Exemplo ilustrativo. Confirme que sua sessão de administração está permitida antes de aplicar. Uma regra incorreta pode bloquear seu acesso.

```routeros
# Permitir conexões estabelecidas e relacionadas
/ip firewall filter add chain=input action=accept connection-state=established,related,untracked comment="INPUT: established/related"

# Descartar conexões inválidas
/ip firewall filter add chain=input action=drop connection-state=invalid comment="INPUT: drop invalid"

# Permitir ICMP
/ip firewall filter add chain=input action=accept protocol=icmp comment="INPUT: ICMP"

# Permitir administração a partir da LAN confiável
/ip firewall filter add chain=input action=accept in-interface=LAN comment="INPUT: LAN confiável"

# Descartar demais acessos ao roteador
/ip firewall filter add chain=input action=drop comment="INPUT: drop restante"
```

> A ordem das regras importa. Em ambientes com VLANs, VPNs, IPv6 ou serviços específicos, crie permissões explícitas antes da regra final de descarte. Proteja também `/ipv6 firewall`.

## 9. VLAN

```routeros
# Criar interface VLAN
/interface vlan add name=vlan10 interface=BRIDGE vlan-id=10

# Consultar VLANs
/interface vlan print
/interface bridge vlan print
/interface bridge port print

# Consultar configuração do bridge
/interface bridge print detail
```

> Em RouterOS 7, a configuração de VLAN em bridge costuma envolver `bridge vlan` e `bridge port` com `vlan-filtering`. Planeje portas tagged/untagged e acesso de gerenciamento antes de ativar o filtro, para evitar perder acesso ao equipamento.

## 10. VPN WireGuard

```routeros
# Criar interface WireGuard
/interface wireguard add name=wg-site listen-port=13231

# Consultar chave pública e detalhes
/interface wireguard print detail

# Consultar peers
/interface wireguard peers print detail

# Adicionar endereço à interface
/ip address add address=10.10.10.1/24 interface=wg-site

# Exemplo de peer (substitua chave e allowed-address)
/interface wireguard peers add interface=wg-site public-key="CHAVE_PUBLICA_DO_PEER" allowed-address=10.10.10.2/32 endpoint-address=203.0.113.10 endpoint-port=13231 persistent-keepalive=25
```

> Configure também a liberação da porta UDP na entrada WAN, rotas para as redes remotas e regras de firewall apropriadas. `allowed-address` participa da seleção de tráfego e da validação de origem do peer.

## 11. Ferramentas de diagnóstico

```routeros
# Ping
/ping 1.1.1.1 count=5

# Traceroute
/tool traceroute 8.8.8.8

# DNS lookup
:put [:resolve example.com]

# Torch (análise de tráfego em uma interface)
/tool torch interface=LAN

# Bandwidth test (use com cautela)
/tool bandwidth-test address=192.0.2.10 direction=both

# Monitorar recursos
/system resource monitor

# Monitorar interface
/interface monitor-traffic WAN
```

## 12. Monitoramento e logs

```routeros
# Logs
/log print
/log print follow

# Uso de CPU e memória
/system resource print

# Estado de serviços
/ip service print

# SNMP
/snmp print
/snmp community print
```

> Restrinja comunidades SNMP por endereço de origem e prefira SNMPv3 quando disponível e suportado pela plataforma/ambiente.

## 13. Backup e exportação

```routeros
# Backup binário
/system backup save name=antes-mudanca

# Exportar configuração em texto
/export file=config-antes-mudanca

# Exportação completa (inclui informações sensíveis em alguns cenários)
/export show-sensitive

# Ver arquivos
/file print
```

> Arquivos `.backup` são específicos do RouterOS e devem ser tratados como dados sensíveis. Guarde exportações e backups em local seguro; não publique segredos, chaves ou senhas no GitHub.

## 14. Checklist rápido de troubleshooting

1. **Camada física:** cabo, PoE, LEDs, negociação e erros da interface.
2. **Endereço:** `/ip address print` e `/ip arp print`.
3. **DHCP:** `/ip dhcp-server lease print` e `/ip pool print`.
4. **Rota:** `/ip route print detail`.
5. **DNS:** `/ip dns print` e `:resolve example.com`.
6. **Firewall/NAT:** `/ip firewall filter print stats` e `/ip firewall nat print`.
7. **Caminho:** `/ping`, `/tool traceroute` e `/tool torch`.
8. **Recursos:** `/system resource print` e `/log print`.

## 15. Cuidados antes de alterar produção

- Faça backup e exporte a configuração.
- Use Safe Mode (`Ctrl+X` no terminal) ao fazer mudanças remotas arriscadas; confirme que o modo seguro está ativo.
- Mantenha uma rota de acesso alternativa ou acesso local/console quando possível.
- Confira a ordem das regras de firewall.
- Teste mudanças em laboratório antes de replicar em clientes.
- Remova ou masque dados sensíveis antes de compartilhar exports.

## Referências oficiais

- [RouterOS Documentation](https://help.mikrotik.com/docs/)
- [MikroTik RouterOS](https://mikrotik.com/software)
- [MikroTik Wiki — Manual](https://wiki.mikrotik.com/wiki/Manual:TOC)
