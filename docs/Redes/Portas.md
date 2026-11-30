---
description: O que são portas de rede, as faixas de portas e a tabela das portas mais comuns com seus serviços.
tags:
  - redes
  - portas
---

# Portas de rede

Portas são números que direcionam a comunicação para o serviço certo dentro de uma máquina. Elas aparecem em praticamente todo log de firewall, proxy e conexão, e reconhecer as principais acelera muito a análise.

!!! abstract "Resumo rápido"
    - As portas vão de `0` a `65535`.
    - `0` a `1023`: bem conhecidas (HTTP `80`, HTTPS `443`, SSH `22`, DNS `53`).
    - `1024` a `49151`: registradas por aplicações.
    - `49152` a `65535`: dinâmicas, usadas pelo cliente durante a conexão (portas efêmeras).

## Conceito

Portas de rede são identificadores numéricos usados para direcionar a comunicação entre dispositivos. Elas funcionam como portas lógicas de entrada e saída que permitem que um único endereço IP ofereça vários serviços ao mesmo tempo, como navegação web, e-mail e acesso remoto.

No modelo TCP/IP, cada conexão é identificada pelo IP e pela porta de origem e de destino, o que permite que várias conexões aconteçam simultaneamente.

### Como funcionam

Quando você acessa um site, o navegador se conecta ao IP do servidor na porta `80` (HTTP) ou `443` (HTTPS). O sistema operacional do servidor sabe que deve entregar esse tráfego ao serviço web porque ele está escutando naquela porta.

### Faixas de portas

| Faixa | Nome | Uso |
|-------|------|-----|
| `0` a `1023` | Bem conhecidas (*well-known ports*) | Serviços padrão como HTTP (`80`), SSH (`22`) e DNS (`53`) |
| `1024` a `49151` | Registradas (*registered ports*) | Softwares e aplicações específicas que não fazem parte do núcleo do sistema |
| `49152` a `65535` | Dinâmicas ou privadas (*dynamic/private ports*) | Usadas temporariamente pelos clientes durante as conexões (portas efêmeras) |

### Portas e serviços

| Porta padrão | Serviço | Finalidade | Alternativas e notas |
|--------------|---------|------------|----------------------|
| `21` | FTP | Transferência de arquivos (sem criptografia) | `2121` |
| `22` | SSH / SFTP | Acesso remoto seguro / FTP sobre SSH (criptografado) | `2222` |
| `23` | Telnet | Acesso remoto (sem criptografia) | |
| `25` | SMTP | Envio de e-mails | `587` (STARTTLS), `465` (SSL) |
| `53` (TCP/UDP) | DNS | Resolução de nomes de domínio | |
| `80` | HTTP | Comunicação web sem criptografia | `8080`, `8000`, `8888` |
| `88` | Kerberos | Autenticação em redes corporativas | |
| `110` | POP3 | Recebimento de e-mails (simples) | `995` (com SSL) |
| `123` (UDP) | NTP | Sincronização de tempo entre dispositivos | |
| `143` | IMAP | Recebimento de e-mails (sincronização) | `993` (com SSL) |
| `161` (UDP) | SNMP | Monitoramento de dispositivos de rede | `162` (trap) |
| `389` | LDAP | Diretório de autenticação e informações | `636` (LDAPS) |
| `443` | HTTPS | Comunicação web com criptografia (TLS/SSL) | `8443` |
| `445` | SMB/CIFS | Compartilhamento de arquivos e impressoras (Windows) | `139` (NetBIOS) |
| `465` | SMTP (SSL) | Envio de e-mails com criptografia | |
| `990` | FTPS | FTP com criptografia (SSL/TLS) | |
| `993` | IMAP (SSL) | Recebimento de e-mails com criptografia | |
| `995` | POP3 (SSL) | Recebimento de e-mails com criptografia | |
| `3306` | MySQL | Banco de dados relacional | |
| `3389` | RDP | Acesso remoto a desktops Windows | `3390` |
| `5432` | PostgreSQL | Banco de dados relacional | |
| `6379` | Redis | Armazenamento em memória (chave-valor) | |
| `27017` | MongoDB | Banco de dados NoSQL | |

## Exemplo

Portas em escuta num servidor Linux. Cada linha mostra o protocolo, o endereço e a porta, e o processo que está escutando:

```bash
ss -tulnp
```

```text title="Saída (trecho)"
Netid State  Local Address:Port  Process
tcp   LISTEN 0.0.0.0:22          users:(("sshd",pid=812,fd=3))
tcp   LISTEN 0.0.0.0:443         users:(("nginx",pid=1044,fd=6))
tcp   LISTEN 127.0.0.1:5432      users:(("postgres",pid=990,fd=5))
```

No Windows, o equivalente é `netstat -ano` (ou `Get-NetTCPConnection -State Listen` no PowerShell).

## O que olhar numa investigação

- [ ] A porta de destino bate com o serviço esperado? Tráfego web em `4444` ou SSH em `443` merece atenção.
- [ ] Serviços sem criptografia (`21`, `23`, `80`, `110`, `143`) expostos ou em uso podem vazar credenciais.
- [ ] Portas de administração (`22`, `3389`, `445`, `5985`) acessíveis a partir da internet?
- [ ] Bancos de dados (`3306`, `5432`, `6379`, `27017`) escutando em `0.0.0.0` em vez de `127.0.0.1`?
- [ ] Em conexões de saída, a porta de origem costuma ser efêmera. Uma porta baixa como origem é incomum.

## Armadilhas e falsos positivos

- **Porta não é prova de serviço:** qualquer programa pode escutar em qualquer porta. Confirme o processo (`ss -p`, `netstat -b`) ou o protocolo no tráfego.
- **Portas alternativas:** muitas aplicações legítimas usam `8080`, `8443` ou portas altas. Compare com o inventário do ambiente antes de alertar.

## Referências

- [IANA: registro de nomes de serviço e números de porta](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC 6335: procedimentos da IANA para números de porta](https://www.rfc-editor.org/rfc/rfc6335)
