# SECTEC Newsletter

**This Month in Brazilian Science, Tech & Innovation** é uma newsletter mensal do Setor de Ciência, Tecnologia e Inovação (SECTEC) da Embaixada do Brasil em Nova Délhi, escrita em inglês para um público indiano interessado em pesquisa, inovação e economia digital.

Aqui você encontra:
- **Um editor offline** (abre no navegador) para montar a edição
- **Um template de contatos** (para você manter a lista real fora do git)
- **O arquivo das edições** (JSON + `.eml` + PDF)

---

## 📁 Estrutura do repositório

```
/
├── editor/              # Editor HTML (abrir no Chrome/Edge)
│   └── index.html
├── assets/              # Logos e ativos compartilhados
├── contacts/            # Template (a lista real não deve entrar no git)
│   └── contacts.template.csv
├── issues/              # Arquivo das edições publicadas
│   ├── 001/
│   │   ├── issue.json   # Fonte (recarrega no editor)
│   │   ├── issue.eml    # E-mail enviado (Outlook)
│   │   └── issue.pdf    # PDF de arquivo
│   └── ...
├── README.md
└── WORKFLOW.md          # Processo mensal (passo a passo + diretrizes editoriais)
```

---

## 🚀 Começo rápido (2 minutos)

### 1) Compor uma nova edição

1. Abra `editor/index.html` no Chrome ou Edge (duplo-clique).
2. Se for continuar a partir da edição anterior, clique em **Carregar** e selecione o `issue.json` mais recente em `issues/`.
3. Preencha os campos no painel esquerdo e acompanhe o preview à direita.
4. Ao finalizar:
   - Clique em **Salvar JSON** e salve como `issues/00X/issue.json`
   - Clique em **Baixar .eml (Outlook)** e mova para `issues/00X/issue.eml`
   - Clique em **Exportar PDF** e salve como `issues/00X/issue.pdf`

### 2) Enviar pelo Outlook (com privacidade)

1. Abra o `.eml` (duplo-clique) para gerar um rascunho no Outlook.
2. Abra sua lista local de contatos (criada a partir de `contacts/contacts.template.csv`), selecione a coluna de e-mails e copie.
3. Cole no campo **BCC** do Outlook e envie.

**Regra de ouro:** sempre **BCC**, nunca **To/CC** (privacidade/LGPD).  
**Dica:** listas com mais de ~100 destinatários → envie em lotes (ex.: 70–90) para evitar limitações do servidor.

---

## 🧩 O editor (o que ele entrega)

O editor é um único arquivo HTML, **sem dependências**, funciona **offline** e gera:
- **`.eml`**: rascunho pronto para o Outlook (recomendado; preserva formatação)
- **`.htm`**: alternativa para abrir no navegador e copiar/colar no Outlook
- **PDF**: via diálogo de impressão do navegador (“Salvar como PDF”)
- **`issue.json`**: “fonte” da edição (para reabrir e reutilizar no próximo mês)

---

## 📰 Formato da newsletter (5 seções)

Ordem fixa:

| Seção | Tamanho (guia) | Objetivo |
|---|---:|---|
| **Editor's Note** | ~120 palavras | Abertura pessoal e analítica (1º pessoa). |
| **The Big Picture** | ~100 palavras | O fato mais importante do mês + “so what”. |
| **From Brazil** | 4 itens curtos | Itens do Brasil relevantes para um leitor na Índia. |
| **Through a Brazilian Lens** | ~120 palavras | Observação editorial / análise comparativa (1º pessoa). |
| **Upcoming** | 4 itens | Datas · descrição · link. |

Diretrizes completas (tom, escrita, critérios, rotina mensal) em `WORKFLOW.md`.

---

## 🎨 Identidade visual (referência)

| Elemento | Valor |
|---|---|
| Azul (navy) | `#1C2443` |
| Verde | `#22A749` |
| Amarelo | `#FFDF24` |
| Fonte corpo | Georgia (serif) |
| Fonte “labels” | Arial (sans-serif) |

Logos usados no envio (referenciados por URL oficial do `gov.br`):
- Embaixada: `https://www.gov.br/mre/pt-br/embaixada-nova-delhi/embassy-of-brazil-in-new-delhi/logos/embaixadas_new-delhi-azul.png/@@images/image`
- PDI: `https://www.gov.br/mre/pt-br/embaixada-nova-delhi/embassy-of-brazil-in-new-delhi/logos/logo-pdi-transparent.png/@@images/image`

---

## 🧾 Descadastro (unsubscribe)

Cada edição instrui: *“To opt out, reply to this e-mail with UNSUBSCRIBE in the subject line.”*  
Quando chegar um pedido:

1. Atualize sua lista local de contatos (fora do git)
2. Remova o e-mail e salve

---

## ✉️ Contato

Assuntos editoriais e assinatura: **scitech.newdelhi@itamaraty.gov.br**

---

## Licença

Uso interno da Embaixada do Brasil em Nova Délhi. O código e os templates podem ser adaptados por outros postos brasileiros para o mesmo propósito.
