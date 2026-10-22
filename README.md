<div align="center">

<img src="assets/logo-delhi.png" alt="Embaixada do Brasil em Nova Délhi" width="280">

# SECTEC Newsletter

### *This Month in Brazilian Science, Tech & Innovation*

Newsletter mensal do **Setor de Ciência, Tecnologia e Inovação (SECTEC)** da Embaixada do Brasil em Nova Délhi,
escrita em inglês para leitores indianos interessados em pesquisa, inovação e economia digital.

![HTML único](https://img.shields.io/badge/editor-1%20arquivo%20HTML-1C2443)
![Offline](https://img.shields.io/badge/funciona-offline-22A749)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-FFDF24?labelColor=1C2443)
![Saídas](https://img.shields.io/badge/sa%C3%ADda-.eml%20%7C%20.htm%20%7C%20PDF-1C2443)

</div>

---

## ✨ O que é

Um **editor de newsletter num único arquivo HTML**. Você abre no navegador, preenche os campos à esquerda, vê o resultado ao vivo à direita e exporta um e-mail pronto para o Outlook. Não precisa de servidor, instalação, conta nem internet.

O editor foi pensado para o SECTEC Nova Délhi, mas qualquer posto brasileiro pode adaptá-lo: título, logo, e-mail de contato, nomes das seções e rodapé são configuráveis.

## 🚀 Começo rápido

1. Abra **`editor/index.html`** no Chrome ou no Edge (duplo-clique).
2. **Primeiro uso:** expanda **⚙ Configurações do Posto** e ajuste título, logo, e-mail e rodapé.
3. **Edição seguinte:** clique em **Carregar** e escolha o `.json` do mês anterior em `issues/`.
4. Clique no título de cada seção para expandi-la, escreva e acompanhe o preview.
5. Exporte:

| Botão | Gera | Para quê |
|---|---|---|
| **Salvar JSON** | `AAAA-MM-sectec-newsletter.json` | Fonte da edição, com fotos e configurações. Recarrega no mês seguinte. |
| **Baixar .eml (Outlook)** | rascunho de e-mail | Envio. Abre no Outlook com a formatação e as imagens embutidas. |
| **Baixar .htm** | `AAAA-MM-sectec-newsletter.htm` | Alternativa: abrir no Chrome, Ctrl+A, Ctrl+C e colar no Outlook. |
| **Copiar HTML** | área de transferência | Colar em outra ferramenta de envio. |
| **Exportar PDF** | diálogo de impressão | Cópia de arquivo ("Salvar como PDF"). |

## 🧩 Recursos do editor

- **Preview ao vivo** em layout de e-mail compatível com Outlook (tabelas e `<font>`, sem CSS externo).
- **Painéis redimensionáveis:** arraste a barra central; duplo-clique restaura.
- **Seções recolhíveis** para manter o painel limpo.
- **Formatação leve** nos textos: `**negrito**`, `*itálico*` e `[texto](url)`.
- **Fotos por URL ou arquivo** (foto do editor, Big Picture, 2ª história, Lens, autor da citação e logo). Os arquivos são redimensionados e comprimidos no navegador e embutidos no `.eml` via CID.
- **Citação em destaque** na Lens, em caixa amarela, com nome, cargo e foto do autor.
- **2ª história opcional** em The Big Picture.
- **Texto justificado com hifenização** (liga/desliga no Cabeçalho).
- **Configurações do Posto** (título, logo, e-mail, nomes das seções, rodapé) salvas no JSON, que persistem de uma edição para outra.
- **Nomes de arquivo automáticos** a partir do mês: `March 2026` → `2026-03-sectec-newsletter`.

## 📰 Estrutura da edição

| # | Seção | Tamanho (guia) | Função |
|---|---|---:|---|
| 1 | **Editor's Note** | ~120 palavras | Abertura pessoal e analítica, em 1ª pessoa, com assinatura e foto. |
| 2 | **The Big Picture** | 2–4 frases | O fato mais importante do mês e o "so what". Admite uma 2ª história. |
| 3 | **Through a Brazilian Lens** | 1 parágrafo | Observação editorial, com foto e citação em destaque opcionais. |
| 4 | **From Brazil** | 4 itens | Notícias do Brasil relevantes para quem está na Índia. |
| 5 | **Upcoming** | 4 itens | Data · descrição · link. |

Tom, critérios editoriais e rotina mensal estão em **[WORKFLOW.md](WORKFLOW.md)**.

## 📁 Estrutura do repositório

```
.
├── editor/
│   └── index.html                           # O editor (arquivo único, autocontido)
├── assets/
│   └── logo-delhi.png                       # Logo da Embaixada
├── contacts/
│   └── contacts.template.csv                # Só o formato; a lista real fica fora do git
├── issues/
│   └── AAAA-MM/
│       ├── AAAA-MM-sectec-newsletter.json   # Fonte (recarrega no editor)
│       ├── AAAA-MM-sectec-newsletter.htm    # Versão enviada
│       └── *.jpg / *.png                    # Fotos originais da edição
├── README.md
└── WORKFLOW.md                              # Processo mensal e diretrizes editoriais
```

## ✉️ Envio pelo Outlook

1. Dê duplo-clique no `.eml`. Ele abre como rascunho.
2. Copie a coluna de e-mails da sua lista local de contatos.
3. Cole em **BCC**. Nunca use To ou CC (privacidade/LGPD).
4. Com mais de ~100 destinatários, envie em lotes de 70 a 90.

Descadastro: o rodapé pede ao leitor que responda com **UNSUBSCRIBE** no assunto. Remova o endereço da lista local; não há nada a commitar.

## 🎨 Identidade visual

| Elemento | Valor |
|---|---|
| Azul (navy) | `#1C2443` |
| Verde | `#22A749` |
| Amarelo | `#FFDF24` |
| Fonte do corpo | Georgia (serif) |
| Fonte dos rótulos | Arial (sans-serif) |

A logo padrão vem da URL oficial no `gov.br`, que renderiza melhor no Outlook:
`https://www.gov.br/mre/pt-br/embaixada-nova-delhi/embassy-of-brazil-in-new-delhi/logos/embaixadas_new-delhi-azul.png/@@images/image`

## 🔒 Privacidade

- A lista real de assinantes **não** entra no repositório. Veja [`contacts/README.md`](contacts/README.md).
- Notas internas de pauta (`ideas.txt`) e rascunhos ficam fora do git (`.gitignore`).

## 📬 Contato

Assuntos editoriais e assinaturas: **scitech.newdelhi@itamaraty.gov.br**

## Licença

Uso interno da Embaixada do Brasil em Nova Délhi. Outros postos brasileiros podem adaptar o código e os templates para o mesmo fim.
