# Prestação de Contas – Comissão de Aprovados IGP

Página pública e simples que presta contas do dinheiro arrecadado pela comissão de aprovados do IGP e do que foi feito com ele: assinatura do Claude (usado para criar mídias, pesquisar fontes etc.) e impulsionamento de postagens no Instagram.

## Princípios (não negociáveis)

- **Nada fancy.** Uma página estática: HTML + CSS + um pouco de JavaScript. Sem framework, sem build, sem bundler, sem npm.
- **Sem servidor, sem banco de dados, sem login, sem integração com cartão, Pix, Meta ou qualquer API.**
- **Atualização manual e semanal:** o responsável edita a planilha, exporta como `.xlsx` e substitui o arquivo no repositório. A página não deve exigir nenhum outro passo.
- Uma única dependência externa: **SheetJS** (leitura do `.xlsx` no navegador), carregada por CDN com versão fixada.
- Funcionar bem no celular (a maior parte do público chega pelo Instagram).

## Estrutura de arquivos

```
index.html                     # página única (markup, estilo e script no mesmo arquivo, ou style.css/app.js ao lado se crescer)
dados/prestacao-contas.xlsx    # planilha exportada; é o único arquivo trocado semanalmente
CLAUDE.md
```

## Fonte de dados: `dados/prestacao-contas.xlsx`

A planilha tem 4 abas. **A página lê apenas as três abas de dados** e calcula tudo a partir delas.

Em todas as abas de dados: cabeçalho na linha 1, um registro por linha, sem células mescladas, sem linhas de total.

### Aba `Entradas` — contribuições recebidas

| Coluna | Tipo | Observação |
| --- | --- | --- |
| Data | data | |
| Contribuinte | texto | **Não exibir na página** (privacidade). |
| Valor (R$) | número | O "R$" é só formatação. |
| Observação | texto | Ex.: "Pix". Não exibir. |

### Aba `Gastos` — saídas de dinheiro

| Coluna | Tipo | Observação |
| --- | --- | --- |
| Data | data | |
| Categoria | texto | Exatamente um de: `Assinatura Claude`, `Impulsionamento Instagram`, `Outros`. |
| Descrição | texto | Pode ser exibida. |
| Valor (R$) | número | |
| Comprovante / Obs. | texto | Opcional. |

### Aba `Mídias` — mídias criadas e resultado das postagens

| Coluna | Tipo | Observação |
| --- | --- | --- |
| Data | data | |
| Tipo | texto | `Post`, `Carrossel`, `Reels`, `Story` ou `Arte`. |
| Tema / Título | texto | Uma linha = uma mídia criada. |
| Publicada | booleano | TRUE/FALSE. |
| Impulsionada | booleano | TRUE/FALSE. |
| Alcance (pessoas) | número | Vazio se não publicada. |
| Interações | número | Vazio se não publicada. |
| Link | texto | URL da postagem, opcional. |

### Aba `Resumo` — ignorar

Existe só para conferência humana. Contém fórmulas e um layout de rótulo/valor. **A página não deve ler esta aba**: as bibliotecas podem devolver a fórmula em vez do resultado, e a posição das células pode mudar.

## Indicadores que a página mostra

Todos calculados no navegador a partir das abas acima:

**Financeiro**
- Total arrecadado = soma de `Entradas[Valor (R$)]`
- Gasto com assinatura Claude = soma de `Gastos[Valor (R$)]` onde Categoria = `Assinatura Claude`
- Gasto com impulsionamento = soma onde Categoria = `Impulsionamento Instagram`
- Outros gastos = soma onde Categoria = `Outros`
- Total gasto = soma de todos os gastos
- Saldo em caixa = Total arrecadado − Total gasto

**Alcance e produção**
- Nº de contribuições = linhas de `Entradas` com valor
- Mídias criadas = linhas de `Mídias` com Tema / Título preenchido
- Mídias publicadas = `Publicada` = TRUE
- Postagens impulsionadas = `Impulsionada` = TRUE
- Alcance somado das postagens = soma de `Alcance (pessoas)`
- Interações = soma de `Interações`

**Data da última atualização:** a data mais recente encontrada nas três abas.

Opcional, se couber sem complicar: lista dos gastos (data, categoria, descrição, valor) e lista das mídias publicadas (data, tipo, tema, alcance, link).

## Regras de implementação

- **Ler colunas pelo nome do cabeçalho, nunca pela posição.** A planilha pode ganhar colunas novas.
- Ignorar linhas totalmente vazias. Tratar célula vazia como 0 nas somas.
- Usar `XLSX.read(..., { cellDates: true })` para receber datas como `Date`.
- Aceitar booleanos tanto como `true`/`false` quanto como texto `"TRUE"`/`"FALSE"`/`"VERDADEIRO"`/`"FALSO"`.
- Formatar valores em pt-BR: moeda com `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })`, números com separador de milhar, datas como dd/mm/aaaa.
- Se o arquivo não carregar ou faltar uma aba/coluna esperada, mostrar uma mensagem clara na página (ex.: "Não foi possível carregar os dados") em vez de números zerados.
- **Rótulo do alcance:** escrever "alcance somado das postagens", e não "pessoas atingidas". A mesma pessoa pode ter visto mais de uma postagem, então a soma superestima o número de pessoas únicas. Uma nota curta na página pode explicar isso.

## Privacidade

- Nunca exibir nomes de contribuintes nem a coluna Observação de `Entradas`.
- Não publicar números de comprovantes, chaves Pix ou dados bancários.

## Hospedagem e teste local

- Pensado para hospedagem estática gratuita (ex.: GitHub Pages).
- A página busca o `.xlsx` com `fetch`, o que **não funciona abrindo o `index.html` direto do disco** (`file://`). Para testar localmente: `python3 -m http.server` na pasta do projeto e abrir `http://localhost:8000`.

## Atualização semanal (para o responsável)

1. Lançar as novas linhas em `Entradas`, `Gastos` e `Mídias`.
2. Exportar a planilha como `.xlsx`.
3. Substituir `dados/prestacao-contas.xlsx` mantendo exatamente esse nome.
4. Publicar (commit/push). Nada mais precisa mudar.
