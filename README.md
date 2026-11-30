<div align="center">

<img src="docs/assets/arara.svg" alt="Logo do BlueBird" width="96">

# BlueBird

**Base de conhecimento de defesa cibernética (Blue Team) em português.**

Notas práticas sobre SIEM, logs e redes, escritas para serem consultadas.

[**Acessar o site**](https://0x107u5.github.io/BlueBird/) ·
[Blog](https://0x107u5.github.io/BlueBird/blog/)

[![Deploy](https://github.com/0x107u5/BlueBird/actions/workflows/main.yml/badge.svg)](https://github.com/0x107u5/BlueBird/actions/workflows/main.yml)
[![Licença](https://img.shields.io/github/license/0x107u5/BlueBird)](LICENSE)

</div>

![Página inicial do BlueBird](.github/assets/home.png)

## Sobre

O BlueBird reúne conteúdo de referência para analistas de SOC e profissionais de segurança. Cada nota segue o mesmo formato: um resumo rápido no topo, a explicação do conceito, um exemplo real anonimizado, como buscar e detectar, e as referências.

| Seção | Conteúdo |
|-------|----------|
| **SIEM** | Conceitos e guias por plataforma, começando pelo Google SecOps (UDM, YARA-L, ingestão) |
| **Logs** | Fontes de log do Windows, Linux e rede, e o que olhar em cada uma |
| **Redes** | Referência rápida de IPv4 e portas |
| **Blog** | Write-ups (com seção própria), casos investigados e novidades |

## Prévia

| Nota técnica | Nota do Google SecOps |
|:---:|:---:|
| ![Nota sobre portas de rede](.github/assets/portas.png) | ![Nota sobre campos chave-valor no UDM](.github/assets/nota-udm.png) |

## Rodando localmente

### Pré-requisitos

- [Git](https://git-scm.com/)
- [Python](https://www.python.org/) 3.11 ou mais recente (o deploy usa 3.12)

### Passo a passo

1. Clone o repositório e entre na pasta:

    ```bash
    git clone https://github.com/0x107u5/BlueBird.git
    cd BlueBird
    ```

2. Crie e ative um ambiente virtual (recomendado):

    ```bash
    python -m venv .venv
    source .venv/bin/activate      # Linux e macOS
    .venv\Scripts\activate         # Windows (PowerShell)
    ```

3. Instale as dependências:

    ```bash
    pip install -r requirements.txt
    ```

4. Suba o servidor local:

    ```bash
    zensical serve
    ```

5. Abra [http://localhost:8000](http://localhost:8000) no navegador. O site recarrega sozinho a cada arquivo salvo, e posts marcados como rascunho (`draft: true`) aparecem só localmente.

Para gerar a versão estática, igual à publicada, rode `zensical build`. O resultado fica na pasta `site/`.

> [!TIP]
> Se a porta `8000` estiver ocupada, use `zensical serve -a localhost:8001`.

## Estrutura do projeto

```text
.
├── docs/                 # Conteúdo do site (Markdown)
│   ├── SIEM/             # Conceitos de SIEM e Google SecOps
│   ├── Logs/             # Windows, Linux e rede
│   ├── Redes/            # IPv4 e portas
│   ├── blog/posts/       # Posts do blog (inclusive write-ups)
│   └── assets/           # Logo e imagens
├── templates/            # Modelos de nota, post e write-up
├── GUIA-DE-ESTILO.md     # Padrão de escrita das notas
└── mkdocs.yml            # Configuração do site e menu
```

## Publicação

O site é gerado com [Zensical](https://zensical.org) e publicado no GitHub Pages pelo GitHub Actions. Todo push na `main` dispara um novo deploy, e todo pull request roda o build para validar os links.

## Licença

Distribuído sob a [licença MIT](LICENSE).
