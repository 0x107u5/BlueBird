---
date: AAAA-MM-DD
authors:
  - 0x107u5
categories:
  - Writeups        # obrigatório para aparecer na seção Writeups do blog
  - SIEM            # opcional, uma segunda categoria: Avisos, SIEM, Google SecOps, Logs, Redes
tags:
  - nome-da-plataforma
  - tecnica-ou-assunto
slug: nome-do-desafio
draft: true         # remova quando quiser publicar
---

# Write-up: nome do desafio ou caso

Resumo de uma ou duas frases: qual era o cenário e o que a investigação revelou. É o que aparece na listagem do blog.

<!-- more -->

<!-- Obrigatório: o essencial para quem está com pressa. O detalhe vem nas seções abaixo. -->
!!! abstract "Resumo rápido"
    - **Plataforma:** nome da plataforma ou "caso real (anonimizado)". Dificuldade, se houver.
    - **Cenário:** o que aconteceu, em uma frase.
    - **Técnicas:** IDs do MITRE ATT&CK, como `T1110` e `T1059.001`.
    - **Fontes de dados:** logs e ferramentas usados, como `Security.evtx`, Sysmon, Google SecOps.
    - **Lição principal:** a coisa mais útil que fica para o dia a dia.

<!-- Use este aviso em CTFs e laboratórios públicos, que têm respostas. Apague em casos reais. -->
!!! warning "Atenção"
    Este write-up contém as respostas do desafio. Tente resolver antes de ler.

## Cenário

O enunciado ou a situação inicial: o que foi entregue (logs, imagem de disco, pcap, acesso a um SIEM) e qual era a pergunta a responder.

## Investigação

Os passos na ordem em que você fez, com o que procurou e o que encontrou. Explique o raciocínio antes de cada consulta ou comando.

### Passo 1: título curto do que você fez

O que você procurou e por quê.

```text title="Consulta ou comando"
cole aqui a consulta, o comando ou o trecho de log
```

O que o resultado mostrou.

### Passo 2: título curto do que você fez

<!-- Repita quantos passos forem precisos. Em CTFs com perguntas, um passo por pergunta funciona bem. -->

## Linha do tempo

<!-- Opcional. Útil quando o caso tem várias etapas. -->

| Horário (UTC) | Evento | Fonte |
|---------------|--------|-------|
| `AAAA-MM-DD HH:MM` | O que aconteceu | Log ou ferramenta |

## Indicadores

<!-- Opcional. Use sempre os valores anonimizados da seção 7 do guia de estilo. -->

| Tipo | Valor | Contexto |
|------|-------|----------|
| IP | `203.0.113.45` | Origem das tentativas de logon |
| Hash | `SHA256 truncado...` | Arquivo baixado pelo atacante |

## Detecção

Como pegar esse comportamento no futuro. Uma aba por ferramenta.

=== "Google SecOps"

    ```text title="Busca UDM"
    metadata.event_type = "EXEMPLO"
    ```

=== "Outra ferramenta"

    ```text
    consulta equivalente
    ```

## Lições aprendidas

- O que funcionou na investigação
- O que você faria diferente
- Notas do BlueBird relacionadas, com link relativo: `[UDM](../../SIEM/Google-SecOps/udm.md)`

## Referências

- [Página do desafio ou laboratório](https://example.com)
- [MITRE ATT&CK: técnica usada](https://attack.mitre.org/)
