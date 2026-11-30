---
description: Como funcionam os campos chave-valor do UDM (additional.fields e labels), como buscar neles e as armadilhas mais comuns.
tags:
  - google-secops
  - udm
  - parser
---

# Campos chave-valor no UDM

Nem todo dado de um log tem um campo próprio no UDM (Unified Data Model). Para não perder essa informação, o UDM tem campos **chave-valor**, onde o parser guarda pares `chave = valor` livres. Saber onde eles ficam e como buscar neles evita a situação de "o dado está no log bruto, mas não acho na busca".

!!! abstract "Resumo rápido"
    - O destino mais comum para dado sem campo próprio é `additional.fields`.
    - Contexto de entidade (usuário, host, recurso) vai em `labels` dentro de `attribute`, por exemplo `principal.user.attribute.labels`.
    - Busque sempre com a sintaxe de mapa: `additional.fields["chave"] = "valor"`.
    - Comparar `.key` e `.value` separados pode casar a chave de um par com o valor de outro.
    - Campo chave-valor é último recurso: se existe campo UDM próprio, o parser deveria usá-lo.

## Conceito

O UDM tem centenas de campos tipados (`principal.ip`, `target.user.userid`, `network.http.method`). Mesmo assim, cada produto tem dados que não cabem em nenhum deles: o ID interno de uma política, o nome de um tenant, um código de erro proprietário.

Para esses casos, o UDM oferece dois tipos de estrutura chave-valor:

| Estrutura | Formato | Uso típico |
|-----------|---------|------------|
| `additional.fields` | Mapa `chave → valor`, onde o valor pode ser texto, número, booleano ou lista | Qualquer dado do evento sem campo UDM próprio |
| `Label` (campos `labels` e `*_fields`) | Lista de pares `key` / `value`, ambos texto | Contexto de uma entidade ou de um resultado |

## Onde aparece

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

## Exemplo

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
    Na busca e nas regras, use `additional.fields["politica_id"] = "POL-0042"` em vez de comparar `.key` e `.value` separados. A seção [Armadilhas](#comparar-key-e-value-separados) mostra por quê.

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

## Detecção e busca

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

## O que olhar numa investigação

- [ ] O dado está no log bruto mas não num campo UDM tipado? Procure em `additional.fields` primeiro.
- [ ] Qual é o nome exato da chave? Copie de um evento UDM real, não do log bruto (o parser pode renomear).
- [ ] O valor está como texto ou como número? `"42"` e `42` não são iguais na comparação.
- [ ] O rótulo veio do log ou da ingestão? Se está em `metadata.ingestion_labels`, foi definido no feed ou no forwarder.
- [ ] O mesmo dado aparece com chaves diferentes em parsers diferentes? Considere uma extensão de parser para padronizar.

## Armadilhas e falsos positivos

### Comparar `.key` e `.value` separados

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

### Outras armadilhas

- **Chave renomeada pelo parser:** uma atualização do parser pode renomear ou mover a chave, e a regra para de disparar sem erro nenhum.
- **Busca lenta:** filtrar só por `additional.fields` varre muito dado. Combine com `metadata.log_type` ou `metadata.event_type` para reduzir o volume antes.

## Referências

- [Google SecOps: lista de campos UDM](https://cloud.google.com/chronicle/docs/reference/udm-field-list)
- [Google SecOps: visão geral do UDM](https://cloud.google.com/chronicle/docs/event-processing/udm-overview)
- [Google SecOps: sintaxe YARA-L 2.0](https://cloud.google.com/chronicle/docs/detection/yara-l-2-0-syntax)
- [Google SecOps: sintaxe de parser](https://cloud.google.com/chronicle/docs/reference/parser-syntax)
