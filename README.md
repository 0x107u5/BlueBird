<p align="center">
  <img src="docs/assets/arara.svg" alt="BlueBird" width="96">
</p>

<h1 align="center">BlueBird</h1>

<p align="center">
  Notas de defesa cibernética (Blue Team) em português, diretas ao ponto.<br>
  <a href="https://0x107u5.github.io/BlueBird/"><strong>0x107u5.github.io/BlueBird</strong></a>
</p>

---

O BlueBird reúne notas de referência e write-ups para quem trabalha em SOC, faz threat hunting ou está aprendendo a defender sistemas. A ideia é que cada nota possa ser lida com pressa, no meio de uma investigação, e ainda assim ser útil.

## O que tem no site

| Seção | Conteúdo |
|-------|----------|
| **SIEM** | Conceitos gerais e guias por plataforma. Hoje: Google SecOps (UDM, regras YARA-L, ingestão de dados). |
| **Logs** | Fontes de log do Windows, Linux e rede, e o que olhar em cada uma. |
| **Redes** | Referência rápida de IPv4 e portas. |
| **Blog** | Posts datados: write-ups, casos investigados e novidades. |

## Rodar localmente

Precisa de Git e Python 3.

```bash
git clone https://github.com/0x107u5/BlueBird.git
cd BlueBird
pip install -r requirements.txt
zensical serve
```

O site abre em `http://localhost:8000` e recarrega sozinho quando você salva um arquivo. Ele é gerado com [Zensical](https://zensical.org) a partir do `mkdocs.yml` e da pasta `docs/`.

A cada push na `main`, o GitHub Actions faz o build e publica no GitHub Pages. Pull requests rodam só o build, para pegar erros antes do merge.

## Escrever conteúdo

Antes de tudo, leia o **[guia de estilo](GUIA-DE-ESTILO.md)**: tom, termos técnicos, formato de nota, admonitions e como anonimizar dados. Há uma nota completa de exemplo em [`templates/exemplo-nota.md`](templates/exemplo-nota.md).

### Página ou post?

- **Página** (`docs/SIEM/`, `docs/Logs/`, `docs/Redes/`): referência que você vai atualizar com o tempo, como "Eventos de segurança do Windows".
- **Post** (`docs/blog/posts/`): algo datado, como um write-up ou um caso investigado.

### Nova página

1. Copie [`templates/pagina.md`](templates/pagina.md) para a pasta da seção, por exemplo `docs/Logs/sysmon.md`.
2. Adicione a página no `nav` do `mkdocs.yml`, dentro da seção certa.

### Novo post

1. Copie [`templates/post.md`](templates/post.md) para `docs/blog/posts/AAAA-MM-DD-slug.md`.
2. Preencha o cabeçalho (`date`, `categories`, `tags`, `slug`). Deixe `draft: true` enquanto escreve: o rascunho aparece no `zensical serve`, mas não no site publicado.
3. O texto antes de `<!-- more -->` é o resumo que aparece na listagem do blog.

Categorias aceitas: `Avisos`, `SIEM`, `Google SecOps`, `Logs` e `Redes` (definidas em `categories_allowed` no `mkdocs.yml`). Autores ficam em `docs/blog/.authors.yml`.

### Nova plataforma de SIEM

1. Crie `docs/SIEM/<Plataforma>/index.md`, por exemplo `docs/SIEM/Splunk/index.md`.
2. Adicione a pasta no `nav` do `mkdocs.yml` e uma linha na tabela de `docs/SIEM/index.md`.
3. Se quiser usar como categoria do blog, inclua o nome em `categories_allowed`.

## Estrutura

```
docs/
├── index.md              # Página inicial
├── sobre.md
├── SIEM/
│   └── Google-SecOps/    # UDM, YARA-L, ingestão
├── Logs/                 # Windows, Linux, rede
├── Redes/                # IPv4, portas
└── blog/posts/           # Um arquivo .md por post
templates/                # Modelos de página, post e nota de exemplo
GUIA-DE-ESTILO.md         # Regras de escrita
mkdocs.yml                # Configuração e menu do site
```

## Licença

[MIT](LICENSE)
