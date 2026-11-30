---
description: O que é um endereço IPv4, as classes, os intervalos privados e o APIPA, e por que isso importa ao ler logs.
tags:
  - redes
  - ipv4
---

# Endereço IPv4

O endereço IP identifica cada dispositivo numa rede que usa o protocolo IP. Saber ler um IPv4 é o primeiro passo para entender de onde vem e para onde vai o tráfego que aparece nos logs.

!!! abstract "Resumo rápido"
    - Intervalos privados: `10.0.0.0/8`, `172.16.0.0/12` e `192.168.0.0/16`. Não são roteáveis na internet.
    - `127.0.0.0/8` é loopback (a própria máquina).
    - `169.254.0.0/16` é APIPA: a máquina não conseguiu falar com o servidor DHCP.
    - O IP é **sem conexão** e **não confiável**: não garante entrega, ordem nem integridade dos pacotes.

## Conceito

Um **IP (Internet Protocol)** é um identificador atribuído a cada dispositivo conectado a uma rede que usa o protocolo IP para se comunicar. Ele funciona como o endereço de uma casa: sem ele, os dispositivos não conseguem se localizar nem se comunicar.

O protocolo IP é **sem conexão** e **não confiável**. Isso significa que ele entrega pacotes (datagramas) **sem garantia de entrega, ordem ou integridade**. Essas garantias, quando existem, ficam a cargo de protocolos de camadas acima, como o TCP.

### Classes de endereço

Os endereços IPv4 são divididos em **classes** com base no primeiro octeto:

| Classe | Intervalo | Uso principal |
|--------|-----------|---------------|
| A | `1.0.0.0` a `126.255.255.255` | Redes muito grandes |
| B | `128.0.0.0` a `191.255.255.255` | Redes médias |
| C | `192.0.0.0` a `223.255.255.255` | Redes pequenas |
| D | `224.0.0.0` a `239.255.255.255` | Multicast |
| E | `240.0.0.0` a `255.255.255.255` | Reservado para testes |

!!! note "Observação"
    O intervalo `127.0.0.0/8` fica fora das classes acima porque é reservado para **loopback** (localhost).

### Endereços privados

Alguns intervalos são reservados para redes **privadas**, ou seja, não são roteáveis diretamente na internet:

| Classe | Intervalo privado |
|--------|-------------------|
| A | `10.0.0.0/8` |
| B | `172.16.0.0/12` |
| C | `192.168.0.0/16` |

Esses IPs são usados dentro de redes locais (LANs) e precisam de NAT para acessar a internet pública.

### APIPA

**APIPA (Automatic Private IP Addressing)** é um mecanismo que atribui um IP **automaticamente** quando o servidor DHCP não está disponível.

- Intervalo: `169.254.0.1` até `169.254.255.254`
- Máscara de sub-rede: `255.255.0.0` (`/16`)
- Atribuído **automaticamente** quando o computador não consegue contato com um servidor DHCP.
- **Não permite acesso à internet**, apenas comunicação entre máquinas na mesma sub-rede APIPA.

Situação típica: um computador tenta obter um IP via DHCP, mas o servidor está fora do ar. O sistema então atribui um IP APIPA para permitir alguma conectividade básica.

## Exemplo

Saída do `ipconfig` numa máquina Windows que não conseguiu falar com o DHCP:

```text title="ipconfig (trecho)" hl_lines="3"
Adaptador Ethernet Ethernet:
   Sufixo DNS específico de conexão. . . . . . :
   Endereço IPv4 de Configuração Automática. . : 169.254.37.12
   Máscara de Sub-rede . . . . . . . . . . . . : 255.255.0.0
   Gateway Padrão. . . . . . . . . . . . . . . :
```

## O que olhar numa investigação

- [ ] O IP é privado, loopback, APIPA ou público? Isso diz se o tráfego é interno ou veio de fora.
- [ ] Um IP público aparecendo como origem dentro da rede interna? Pode indicar NAT mal configurado ou falsificação de origem.
- [ ] Máquinas com IP `169.254.x.x` nos logs indicam falha de DHCP, que pode ser problema de rede ou um servidor DHCP indisponível.
- [ ] Tráfego para `127.0.0.1` que sai da máquina não deveria existir.

## Referências

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918: endereços para redes privadas](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 3927: endereços IPv4 link-local (APIPA)](https://www.rfc-editor.org/rfc/rfc3927)
- [RFC 6890: intervalos de endereço para uso especial](https://www.rfc-editor.org/rfc/rfc6890)
