# Workflow mensal

Este documento descreve o processo de ponta a ponta para produzir e enviar cada edição mensal de *This Month in Brazilian Science, Tech & Innovation*.

---

## 1. Ao longo do mês — coleta de material

Mantenha um arquivo de notas contínuo (Google Doc, Obsidian, etc.) com um nome tipo *"SECTEC Brief — próxima edição"*, organizado por seção. Sempre que você ler algo no mês que possa entrar na próxima edição, registre uma linha com o link.

**Fontes para monitorar:**

- **Imprensa brasileira (PT)**: Núcleo, Folha de Ciência, JOTA (regulação), Brazil Journal (deals), caderno de ciência do Estadão
- **Fontes institucionais brasileiras**: MCTI, FINEP, FAPESP, Embrapa, AEB, Fiocruz, Ministério da Saúde
- **Google Alerts (PT)**: crie alertas para termos como *"FINEP edital"*, *"AEB lançamento"*, *"semicondutor Brasil"*, *"MCTI anuncia"*. Alertas em português capturam notícias que não chegam a agregadores em inglês — essa é uma vantagem estrutural.
- **Imprensa indiana**: Mint, Hindu BusinessLine, MoneyControl (tech), Inc42, MediaNama (política digital)

O objetivo é chegar ao dia de edição com pelo menos 8–10 itens candidatos, dos quais você seleciona os 4 melhores para **From Brazil** e o mais importante para **The Big Picture**.

---

## 2. Dia de edição — composição da edição

Reserve ~90 minutos em um dia fixo a cada mês (sugestão: primeira terça-feira).

### 2.1 Abrir o editor

1. Abra `editor/index.html` no Chrome ou Edge
2. Clique em **Carregar** e selecione `issues/AAAA-MM/AAAA-MM-sectec-newsletter.json` do mês anterior
3. Crie a pasta `issues/AAAA-MM/` do novo mês e atualize "Mês e ano" na seção **Cabeçalho**

### 2.2 Escrever cada seção

No editor (e na newsletter) a ordem é Editor's Note → The Big Picture → Through a Brazilian Lens → From Brazil → Upcoming. A ordem recomendada de escrita é outra:

1. **From Brazil** primeiro (concreto, mais fácil de rascunhar a partir das notas)
2. **The Big Picture** (o item âncora do mês)
3. **Upcoming** (em grande parte a partir do calendário)
4. **Through a Brazilian Lens** (observação editorial — exige mais foco)
5. **Editor's Note** por último (com o conjunto pronto, você enquadra a edição melhor)

### 2.3 Voz e tom

- Escreva em **Indian English** profissional: um pouco mais formal que newsletters “US style”; frases completas; vocabulário mais “latino” é ok
- Use **1ª pessoa** na Editor’s Note e na Lens; use **3ª pessoa** no resto
- **Sempre** explique siglas brasileiras na 1ª menção: *"FINEP (Brazil's federal innovation agency)"*
- **Sempre** converta valores do Brasil para um equivalente em USD: *"R$ 23 billion (roughly USD 4.5 billion)"*
- **Nunca** assuma contexto brasileiro do leitor; compare com equivalentes indianos quando fizer sentido: *"comparable in ambition to the India AI Mission"*
- **Evite** palavras “filler” tipo *"vibrant"*, *"exciting"*, *"vision"*
- **Evite** clichês sobre o Brasil (carnaval, futebol, Amazônia como cenário); é uma newsletter séria para público sério

### 2.4 O teste do “e daí?”

Todo item em **From Brazil** precisa responder: *por que isso importa para alguém em Bangalore?* Se não responder, substitua.

Itens que costumam passar no teste:

- Abrem uma oportunidade concreta de cooperação (chamada conjunta, MoU, missão)
- Têm um paralelo direto com a Índia (semicondutores, DPI, biotech, espaço)
- Afetam um setor onde empresas indianas já atuam no Brasil
- Revelam uma capacidade brasileira útil para o leitor conhecer

Itens que costumam falhar:

- Política doméstica brasileira sem leitura internacional
- Anúncios burocráticos rotineiros
- “Vanity items” sobre eventos da Embaixada

---

## 3. Exportar e enviar

### 3.1 Salvar a fonte

Clique em **Salvar JSON** e salve em `issues/AAAA-MM/`. O nome (`AAAA-MM-sectec-newsletter.json`) é gerado automaticamente. Esse é o arquivo-fonte: inclui textos, fotos e as Configurações do Posto, e no próximo mês você o recarrega.

### 3.2 Gerar o e-mail

Clique em **Baixar .eml (Outlook)** para gerar o rascunho de envio. Clique também em **Baixar .htm** e guarde o arquivo em `issues/AAAA-MM/` como registro da versão enviada.

### 3.3 Gerar o PDF de arquivo

Opcional: clique em **Exportar PDF** e, no diálogo de impressão, escolha “Salvar como PDF”.

### 3.4 Enviar

1. Dê duplo-clique no `.eml`. Ele abre no Outlook como rascunho.
2. Abra sua lista local de contatos (a partir de `contacts/contacts.template.csv`), selecione a coluna de e-mails inteira e copie.
3. No rascunho do Outlook, cole no campo **BCC** (nunca To, nunca CC).
4. Defina o assunto. Sugestão: *"This Month in Brazilian Science, Tech & Innovation — [Month Year]"*.
5. **Importante**: se a lista tiver mais de 100 destinatários, envie em lotes de ~80. Outlook/servidores corporativos costumam limitar envios maiores.
6. Envie.

### 3.5 Commit no repositório

```bash
cd sectec-newsletter
git add issues/AAAA-MM/
git commit -m "Edição [Month Year]"
git push
```

---

## 4. Depois do envio

### 4.1 Processar descadastros (unsubscribe)

Monitore a caixa de entrada por respostas com **UNSUBSCRIBE** no assunto. Para cada caso:

1. Abra sua lista local de contatos (fora do repositório)
2. Encontre a linha do remetente e apague
3. Responda brevemente: *"Done. Thank you for having read us."*
4. No fim do dia, não há nada para commitar no git (a lista não é versionada).

```bash
# No git commit needed for contacts
```

### 4.2 Processar sugestões e feedback

A newsletter convida explicitamente a sugestões. Quando receber:

- Arquive boas ideias no seu arquivo de notas da “próxima edição”
- Responda pessoalmente feedbacks substantivos — isso cria relacionamento com leitores engajados, que viram seus melhores distribuidores

### 4.3 Adicionar novos assinantes

Quando alguém pedir para entrar:

1. Abra sua lista local de contatos (fora do repositório)
2. Adicione uma linha com nome, e-mail, instituição
3. Salve localmente

---

## 5. Revisão trimestral

A cada três meses, reserve 30 minutos para revisar:

- **Proxy de abertura**: quantas respostas/encaminhamentos/conversas a newsletter está gerando
- **Saúde das seções**: a Lens continua sendo a parte mais distintiva ou ficou formulaica?
- **Pipeline de fontes**: as fontes monitoradas continuam rendendo material suficiente?
- **Fadiga de formato**: vale experimentar rotações (ex.: um parágrafo convidado “Voice from the field” no lugar da Lens 1x por trimestre)?

Consistência importa mais que perfeição — mas estagnação mata newsletters mais rápido do que erros.
