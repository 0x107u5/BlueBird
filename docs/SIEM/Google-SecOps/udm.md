---
description: O que é o UDM do Google SecOps, a estrutura de um evento, os campos mais usados, campos repetidos, enums e campos chave-valor.
tags:
  - google-secops
  - udm
  - siem
---

# UDM: Unified Data Model

O UDM (Unified Data Model) é o formato para o qual o Google SecOps converte todos os logs ingeridos. Toda busca e toda regra de detecção trabalham em cima dele.

!!! info "Em construção"
    Esta página ainda está sendo escrita. A seção "Buscando no UDM" ainda será preenchida.

## O que é o UDM

Cada produto escreve log do seu jeito. O Windows chama o usuário de `TargetUserName`, um firewall chama de `user`, o CrowdStrike de `UserName`. Se você tivesse que buscar em cada formato, uma investigação simples viraria uma consulta diferente para cada fonte.

O UDM resolve isso. Na ingestão, o **parser** de cada fonte lê o log bruto e preenche os mesmos campos padronizados. Depois disso, o usuário que fez login fica em `target.user.userid`, venha o log do Windows, do Okta ou de uma VPN.

O que isso muda no seu dia a dia:

- **Uma busca cobre todas as fontes.** `principal.ip = "192.0.2.15"` traz o que esse IP fez no firewall, no proxy e no EDR.
- **Uma regra serve para vários produtos.** Uma regra YARA-L de brute force funciona para qualquer fonte que gere eventos `USER_LOGIN`.
- **O log bruto continua guardado.** O UDM é uma visão normalizada, e você sempre pode voltar ao log original para conferir um detalhe.

Além dos eventos, o Google SecOps também guarda **entidades** no UDM: usuários, hosts e recursos vindos de fontes de contexto, como o Active Directory. Esta nota trata dos eventos.

## Estrutura de um evento

Todo evento UDM responde às mesmas perguntas: **o que aconteceu, quem fez, contra o quê e qual foi o resultado**. Cada pergunta tem um bloco de campos:

| Bloco | Responde | Exemplo |
|-------|----------|---------|
| `metadata` | O que aconteceu, quando e de qual fonte | Tipo do evento, horário, produto |
| `principal` | Quem fez a ação | Usuário, host ou processo que iniciou |
| `target` | Contra o quê a ação foi feita | Usuário que logou, arquivo criado, servidor acessado |
| `src` | De onde veio o objeto, quando é diferente do `principal` | Arquivo de origem numa cópia |
| `intermediary` | Quem ficou no meio do caminho | Proxy, balanceador de carga |
| `observer` | Quem viu e registrou o evento, sem participar | Sensor de rede, IDS |
| `about` | Outras entidades citadas no evento | Anexo de um e-mail |
| `network` | Detalhes da conexão | Protocolo, bytes, DNS, HTTP |
| `security_result` | O que o produto de segurança decidiu | Bloqueado, permitido, severidade |
| `additional` | O que não coube em nenhum campo próprio | Veja [Campos chave-valor](#campos-chave-valor) |

`principal`, `target`, `src`, `intermediary`, `observer` e `about` são **substantivos** (*nouns*): todos têm os mesmos subcampos, como `hostname`, `ip`, `user` e `process`. Por isso, `principal.ip` e `target.ip` significam a mesma coisa, só que de lados diferentes da ação.

### Exemplo

Um EDR registrou o `powershell.exe` sendo aberto pelo `winword.exe` na estação `WS-FIN-01`. No UDM, o processo pai fica em `principal` (quem iniciou) e o processo novo fica em `target` (o que foi criado):

```json title="Evento UDM: PROCESS_LAUNCH (trecho)" hl_lines="3 10 12 21"
{
  "metadata": {
    "event_type": "PROCESS_LAUNCH",
    "event_timestamp": "2026-11-30T12:14:03Z",
    "vendor_name": "ExemploEDR",
    "product_name": "ExemploEDR Sensor",
    "log_type": "EXEMPLO_EDR"
  },
  "principal": {
    "hostname": "WS-FIN-01",
    "ip": ["192.0.2.15"],
    "user": { "userid": "joao.silva" },
    "process": {
      "pid": "4120",
      "file": { "full_path": "C:\\Program Files\\Microsoft Office\\root\\Office16\\WINWORD.EXE" }
    }
  },
  "target": {
    "process": {
      "pid": "7344",
      "command_line": "powershell.exe -nop -w hidden -enc SQBFAFgA...",
      "file": {
        "full_path": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
        "sha256": "0000000000000000000000000000000000000000000000000000000000000000"
      }
    }
  },
  "security_result": [{ "action": ["ALLOW"], "severity": "HIGH" }]
}
```

Lendo o evento pelas perguntas: aconteceu um `PROCESS_LAUNCH`, quem fez foi o Word do `joao.silva` na `WS-FIN-01`, o que foi criado foi um PowerShell com comando codificado, e o EDR deixou rodar mas marcou como severidade alta.

## Campos mais usados

Você não precisa decorar as centenas de campos do UDM. Estes são os que aparecem em quase toda investigação.

### Metadata

| Campo | O que guarda |
|-------|--------------|
| `metadata.event_type` | Tipo do evento: `USER_LOGIN`, `PROCESS_LAUNCH`, `NETWORK_CONNECTION`, `NETWORK_HTTP`, `NETWORK_DNS`, `FILE_CREATION`, entre outros |
| `metadata.event_timestamp` | Quando o evento aconteceu na fonte |
| `metadata.log_type` | Fonte que gerou o log, como `WINEVTLOG` ou `OKTA` |
| `metadata.product_event_type` | Código original do produto, como o ID `4625` do Windows |
| `metadata.vendor_name`, `metadata.product_name` | Fabricante e produto |

O `metadata.event_type` é o primeiro filtro de quase toda busca. Ele também define quais campos o parser é obrigado a preencher: um `USER_LOGIN` sempre tem `target.user`, um `PROCESS_LAUNCH` sempre tem `target.process`.

### Quem e o quê (principal e target)

Os mesmos subcampos valem para `principal`, `target` e os outros substantivos:

| Subcampo | O que guarda |
|----------|--------------|
| `.hostname` | Nome do host |
| `.ip` | Endereços IP (é uma lista) |
| `.port` | Porta |
| `.user.userid` | Login do usuário |
| `.user.email_addresses` | E-mails do usuário |
| `.process.pid` | ID do processo |
| `.process.command_line` | Linha de comando completa |
| `.process.file.full_path` | Caminho do executável |
| `.file.full_path`, `.file.sha256` | Arquivo envolvido e seu hash |
| `.url` | URL acessada |

### Rede

| Campo | O que guarda |
|-------|--------------|
| `network.ip_protocol` | `TCP`, `UDP`, `ICMP` |
| `network.application_protocol` | `HTTP`, `DNS`, `SSH`, `RDP` |
| `network.direction` | `INBOUND` ou `OUTBOUND` |
| `network.sent_bytes`, `network.received_bytes` | Volume da conexão |
| `network.dns.questions.name` | Domínio consultado no DNS |
| `network.http.method`, `network.http.response_code` | Método e código de resposta HTTP |
| `network.http.user_agent` | User agent do cliente |

### Resultado

| Campo | O que guarda |
|-------|--------------|
| `security_result.action` | Decisão do produto: `ALLOW`, `BLOCK`, `QUARANTINE` |
| `security_result.severity` | Severidade: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `security_result.rule_name` | Regra ou assinatura que disparou |
| `security_result.summary` | Descrição curta do resultado |

## Campos repetidos (repeated fields)

Alguns campos do UDM guardam **uma lista de valores**, e não um valor só. São os *repeated fields*. Um host pode ter vários IPs, um usuário vários e-mails, uma consulta DNS várias respostas e um evento vários resultados de segurança.

Os mais comuns:

| Campo | Por que é uma lista |
|-------|---------------------|
| `principal.ip`, `target.ip` (e os outros substantivos) | Um host pode ter mais de um IP |
| `principal.mac`, `target.mac` | Uma máquina pode ter mais de uma placa de rede |
| `principal.user.email_addresses` | Um usuário pode ter mais de um e-mail |
| `network.dns.questions`, `network.dns.answers` | Uma consulta DNS pode ter várias perguntas e respostas |
| `security_result` | Mais de um produto ou regra pode avaliar o mesmo evento |
| `security_result.action` | Um resultado pode ter mais de uma ação |
| `intermediary`, `about` | Pode haver vários proxies ou entidades citadas |
| `additional.fields` e os campos `labels` | Guardam vários pares chave-valor |

No JSON do evento, um campo repetido aparece entre colchetes. Este evento tem dois IPs em `principal.ip` e dois resultados em `security_result`:

```json title="Evento UDM (trecho)" hl_lines="3 7 8"
{
  "principal": {
    "ip": ["192.0.2.15", "198.51.100.7"],
    "hostname": "WS-FIN-01"
  },
  "security_result": [
    { "action": ["ALLOW"], "rule_name": "Proxy - categoria permitida" },
    { "action": ["BLOCK"], "rule_name": "DLP - arquivo confidencial" }
  ]
}
```

### Como a busca trata uma lista

Uma comparação com um campo repetido é verdadeira quando **pelo menos um** item da lista atende. Para o evento acima:

| Busca | Resultado | Por quê |
|-------|-----------|---------|
| `principal.ip = "192.0.2.15"` | Encontra | O primeiro IP é igual |
| `principal.ip = "198.51.100.7"` | Encontra | O segundo IP é igual |
| `security_result.action = "BLOCK"` | Encontra | Um dos resultados bloqueou |
| `security_result.action = "ALLOW"` | Encontra | O outro resultado permitiu |
| `principal.ip != "192.0.2.15"` | Encontra | O segundo IP é diferente, e isso basta |

A última linha é a que mais confunde (teste na sua instância antes de usar o `!=` com listas numa regra). Se você quer eventos em que **nenhum** IP é `192.0.2.15`, negue a igualdade:

```text title="Nenhum IP igual a 192.0.2.15"
NOT principal.ip = "192.0.2.15"
```

Outra consequência: duas condições sobre a mesma lista podem ser atendidas por itens diferentes. A busca abaixo encontra o evento, mesmo sem nenhum resultado que seja ao mesmo tempo `BLOCK` e da regra de proxy:

```text title="Condições casando em itens diferentes"
security_result.action = "BLOCK"
AND security_result.rule_name = "Proxy - categoria permitida"
```

É o mesmo problema que aparece nos campos chave-valor, explicado em [Armadilha: comparar `.key` e `.value` separados](#armadilha-comparar-key-e-value-separados).

### Campos repetidos em regras YARA-L

Em YARA-L você pode deixar explícito se a condição vale para algum item ou para todos, com `any` e `all`:

```text title="any e all em YARA-L"
// Algum IP do principal é 192.0.2.15
any $e.principal.ip = "192.0.2.15"

// Nenhum IP do principal é o do servidor de backup
all $e.principal.ip != "203.0.113.10"
```

Quando você atribui um campo repetido a uma variável (`$ip = $e.principal.ip`), a regra avalia o evento uma vez para cada item da lista. Um evento com dois IPs pode cair em dois grupos diferentes no `match`.

## Campos enum

Alguns campos do UDM não aceitam texto livre. Eles só aceitam valores de uma **lista fechada**, definida pelo próprio UDM. São os campos *enum* (de *enumeration*). O `metadata.event_type` é o exemplo mais conhecido: ele só pode ser `USER_LOGIN`, `PROCESS_LAUNCH`, `NETWORK_CONNECTION` ou outro valor da lista, nunca "login" ou "logon".

É isso que permite comparar fontes diferentes. Um firewall escreve `deny`, outro `drop`, outro `blocked`, mas no UDM todos viram `BLOCK` em `security_result.action`.

Os enums que você mais vai usar:

| Campo | Alguns valores possíveis |
|-------|--------------------------|
| `metadata.event_type` | `USER_LOGIN`, `PROCESS_LAUNCH`, `NETWORK_CONNECTION`, `NETWORK_HTTP`, `NETWORK_DNS`, `FILE_CREATION`, `GENERIC_EVENT` |
| `security_result.action` | `ALLOW`, `BLOCK`, `QUARANTINE`, `ALLOW_WITH_MODIFICATION`, `UNKNOWN_ACTION` |
| `security_result.severity` | `INFORMATIONAL`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, `UNKNOWN_SEVERITY` |
| `network.direction` | `INBOUND`, `OUTBOUND`, `BROADCAST`, `UNKNOWN_DIRECTION` |
| `network.ip_protocol` | `TCP`, `UDP`, `ICMP`, `UNKNOWN_IP_PROTOCOL` |
| `network.application_protocol` | `HTTP`, `HTTPS`, `DNS`, `SSH`, `RDP`, `SMB` |
| `principal.platform`, `target.platform` | `WINDOWS`, `LINUX`, `MAC` |

Quase todo enum tem um valor de "não sei" (`UNKNOWN_ACTION`, `UNKNOWN_SEVERITY`, `EVENTTYPE_UNSPECIFIED`). Ele aparece quando o parser não conseguiu mapear o valor original.

### O valor original não se perde

Como o enum só guarda o valor padronizado, o UDM tem campos de texto livre ao lado para guardar o que o produto escreveu. Um firewall registrou um bloqueio com severidade `warn`:

```json title="Log bruto (trecho)"
{ "src": "192.0.2.15", "dst": "203.0.113.80", "action": "deny", "level": "warn" }
```

No UDM, `action` e `severity` recebem o valor da lista, e os campos `*_details` guardam o texto original:

```json title="Evento UDM (trecho)" hl_lines="3 4 5 6"
{
  "security_result": [{
    "action": ["BLOCK"],
    "action_details": "deny",
    "severity": "MEDIUM",
    "severity_details": "warn"
  }]
}
```

Busque pelo enum quando quiser cobrir todas as fontes, e pelo campo `*_details` quando precisar do valor exato de um produto.

### Buscando em campos enum

O valor tem que ser **exatamente** um dos valores da lista, em maiúsculas:

```text title="Certo"
security_result.action = "BLOCK"
AND network.direction = "OUTBOUND"
```

```text title="Errado: não são valores do enum"
security_result.action = "deny"
AND network.direction = "saida"
```

A segunda busca não traz nada, porque nenhum evento tem `deny` em `security_result.action`. Quando não souber os valores possíveis, consulte a [lista de campos UDM](https://cloud.google.com/chronicle/docs/reference/udm-field-list), que traz todos os valores de cada enum.

O mesmo vale para o parser: se ele tentar gravar num enum um valor que não está na lista, a normalização do evento falha. Por isso o parser sempre converte o valor original (`deny` vira `BLOCK`) antes de gravar.

## Campos chave-valor

Nem todo dado de um log tem um campo próprio no UDM. Para não perder essa informação, o UDM tem campos **chave-valor**, onde o parser guarda pares `chave = valor` livres. Saber onde eles ficam e como buscar neles evita a situação de "o dado está no log bruto, mas não acho na busca".

- O destino mais comum para dado sem campo próprio é `additional.fields`.
- Contexto de entidade (usuário, host, recurso) vai em `labels` dentro de `attribute`, por exemplo `principal.user.attribute.labels`.
- Busque sempre com a sintaxe de mapa: `additional.fields["chave"] = "valor"`.
- Campo chave-valor é último recurso: se existe campo UDM próprio, o parser deveria usá-lo.

O UDM tem centenas de campos tipados (`principal.ip`, `target.user.userid`, `network.http.method`). Mesmo assim, cada produto tem dados que não cabem em nenhum deles: o ID interno de uma política, o nome de um tenant, um código de erro proprietário.

Para esses casos, o UDM oferece dois tipos de estrutura chave-valor:

| Estrutura | Formato | Uso típico |
|-----------|---------|------------|
| `additional.fields` | Mapa `chave → valor`, onde o valor pode ser texto, número, booleano ou lista | Qualquer dado do evento sem campo UDM próprio |
| `Label` (campos `labels` e `*_fields`) | Lista de pares `key` / `value`, ambos texto | Contexto de uma entidade ou de um resultado |

### Onde aparecem

Os campos chave-valor que você mais vai encontrar:

| Campo | O que costuma guardar |
|-------|-----------------------|
| `additional.fields` | Dados do evento sem campo próprio |
| `metadata.ingestion_labels` | Rótulos definidos na ingestão (feed, forwarder), não no log |
| `principal.user.attribute.labels`, `target.user.attribute.labels` | Contexto do usuário |
| `principal.asset.attribute.labels`, `target.asset.attribute.labels` | Contexto do host |
| `target.resource.attribute.labels` | Contexto de um recurso (bucket, VM, arquivo na nuvem) |
| `security_result.detection_fields` | Detalhes da detecção (nome da política, assinatura) |
| `security_result.rule_labels` | Metadados da regra que gerou o resultado |

Os campos `principal.labels` e `target.labels` (direto no substantivo) ainda aparecem em parsers antigos, mas a documentação recomenda usar `labels` dentro de `attribute`.

### Exemplo

Um log de proxy traz o campo `categoria_url`, que não tem campo UDM equivalente:

```json title="Log bruto (trecho)"
{
  "src_ip": "192.0.2.15",
  "user": "joao.silva",
  "url": "http://downloads.example.com/arquivo.zip",
  "categoria_url": "Compartilhamento de arquivos",
  "politica_id": "POL-0042"
}
```

No evento UDM, cada valor vira um par com `key` e `value` dentro de `additional.fields`. Repare que em `additional.fields` o valor é tipado (`string_value`):

```json title="Evento UDM (trecho)" hl_lines="6 7 10 11"
{
  "principal": { "ip": ["192.0.2.15"], "user": { "userid": "joao.silva" } },
  "target": { "url": "http://downloads.example.com/arquivo.zip" },
  "additional": {
    "fields": [
      { "key": "categoria_url",
        "value": { "string_value": "Compartilhamento de arquivos" } },

      { "key": "politica_id",
        "value": { "string_value": "POL-0042" } }
    ]
  }
}
```

Nos campos do tipo `Label`, como `security_result.detection_fields`, o par também tem `key` e `value`, mas o `value` já é texto direto, sem tipo:

```json title="Evento UDM (trecho)" hl_lines="4 5"
{
  "security_result": [{
    "detection_fields": [
      { "key": "politica_id", "value": "POL-0042" },
      { "key": "acao_proxy", "value": "permitido" }
    ]
  }]
}
```

Na visualização do evento no Google SecOps, os mesmos dados aparecem achatados, um par por linha:

```text title="Visualização do evento (trecho)"
additional.fields.key                       categoria_url
additional.fields.value.string_value        Compartilhamento de arquivos
additional.fields.key                       politica_id
additional.fields.value.string_value        POL-0042
security_result.detection_fields.key        politica_id
security_result.detection_fields.value      POL-0042
```

!!! tip "Dica"
    Na busca e nas regras, use `additional.fields["politica_id"] = "POL-0042"` em vez de comparar `.key` e `.value` separados. A [armadilha abaixo](#armadilha-comparar-key-e-value-separados) mostra por quê.

No parser, o par é montado num objeto temporário e depois anexado ao campo com `merge`:

```text title="Trecho do parser"
mutate {
  replace => {
    "kv_categoria.key" => "categoria_url"
    "kv_categoria.value.string_value" => "%{categoria_url}"
  }
}
mutate {
  merge => { "event.idm.read_only_udm.additional.fields" => "kv_categoria" }
}
```

### Busca e regras

!!! warning "Atenção"
    O nome da chave depende do parser. Abra um evento real na sua instância e copie a chave exatamente como aparece (maiúsculas e minúsculas contam).

=== "Busca UDM"

    ```text title="Eventos de uma categoria de URL"
    additional.fields["categoria_url"] = "Compartilhamento de arquivos"
    ```

    ```text title="Usuários com um rótulo específico"
    principal.user.attribute.labels["departamento"] = "Financeiro"
    ```

=== "Regra YARA-L"

    Dispara quando um usuário acessa sites de compartilhamento de arquivos mais de 20 vezes em 1 hora.

    ```text title="proxy_compartilhamento_arquivos.yaral"
    rule proxy_compartilhamento_arquivos {
      meta:
        author = "0x107u5"
        description = "Mais de 20 acessos a sites de compartilhamento de arquivos pelo mesmo usuário em 1 hora"
        severity = "Low"

      events:
        $e.metadata.event_type = "NETWORK_HTTP"
        $e.additional.fields["categoria_url"] = "Compartilhamento de arquivos"
        $e.principal.user.userid = $user

      match:
        $user over 1h

      condition:
        #e > 20
    }
    ```

### Armadilha: comparar `.key` e `.value` separados

Um campo chave-valor guarda **vários pares** no mesmo evento. Quando você compara `.key` e `.value` em condições separadas, cada condição pode ser atendida por um par diferente.

Veja este evento, com dois pares em `security_result.detection_fields`:

```json title="Evento UDM (trecho)" hl_lines="4 5"
{
  "security_result": [{
    "detection_fields": [
      { "key": "acao_proxy", "value": "bloqueado" },
      { "key": "usuario_vip", "value": "permitido" }
    ]
  }]
}
```

Você quer achar acessos **permitidos** pelo proxy e escreve a busca assim:

```text title="Busca errada"
security_result.detection_fields.key = "acao_proxy"
AND security_result.detection_fields.value = "permitido"
```

O evento acima aparece no resultado, mesmo tendo sido bloqueado. A chave `acao_proxy` existe (no primeiro par) e o valor `permitido` existe (no segundo par), então as duas condições são verdadeiras, mas em pares diferentes.

Com a sintaxe de mapa, a chave e o valor são comparados no mesmo par, e o evento não aparece:

```text title="Busca certa"
security_result.detection_fields["acao_proxy"] = "permitido"
```

## Buscando no UDM

## Referências

- [Google SecOps: lista de campos UDM](https://cloud.google.com/chronicle/docs/reference/udm-field-list)
- [Google SecOps: visão geral do UDM](https://cloud.google.com/chronicle/docs/event-processing/udm-overview)
- [Google SecOps: sintaxe YARA-L 2.0](https://cloud.google.com/chronicle/docs/detection/yara-l-2-0-syntax)
- [Google SecOps: sintaxe de parser](https://cloud.google.com/chronicle/docs/reference/parser-syntax)
