# PMT Stoving Chart — Leitura de PAQ File

Ferramenta web que lê o arquivo do registrador de temperatura **Datapaq** (PAQ file), calcula o ponto de cura do revestimento interno de tambores de aço e o plota no gráfico **PMT Stoving Chart**. Ela atende dois revestimentos:

- **Standard RDL Lining**
- **Low Bake RDL Lining**

A página toda é um único arquivo, `index.html`. Ela roda inteira no navegador, sem servidor e sem instalação, e os arquivos `.paq` **não saem do computador** de quem usa.

**Site:** https://paulof19-bot.github.io/pmt-stoving-chart/

> **Aviso legal:** a janela de cura recomendada nos gráficos PMT é uma diretriz técnica e não constitui garantia do desempenho final do revestimento. Operar dentro da área verde (*Optimum Stoving*) indica que se pode esperar uma cura satisfatória, mas a qualidade final do revestimento deve ser validada por meio de testes apropriados.

---

## Sumário

1. [Guia de uso (fábrica)](#1-guia-de-uso-fábrica)
2. [Regra de cálculo](#2-regra-de-cálculo)
3. [Gráficos PMT (dados das curvas)](#3-gráficos-pmt-dados-das-curvas)
4. [Arquivos de entrada aceitos](#4-arquivos-de-entrada-aceitos)
5. [Estrutura do código](#5-estrutura-do-código)
6. [Idiomas](#6-idiomas)
7. [Exportação em PDF](#7-exportação-em-pdf)
8. [Publicação](#8-publicação)
9. [Manutenção: tarefas comuns](#9-manutenção-tarefas-comuns)
10. [Limitações conhecidas](#10-limitações-conhecidas)

---

## 1. Guia de uso (fábrica)

1. Abra o site (ou o arquivo `index.html` em qualquer navegador moderno: Chrome, Edge, Firefox ou Safari).
2. Em **Tipo de revestimento**, escolha **Standard RDL Lining** ou **Low Bake RDL Lining**. O navegador guarda a escolha para a próxima visita.
3. Clique em **"Clique ou arraste o PAQ file aqui"** e escolha o arquivo `.paq` do Datapaq, como ele sai do registrador. Também é possível arrastar o arquivo para esse quadro.
4. A página mostra:
   - **Etapa 1:** a temperatura máxima de cada termopar. Desmarque um termopar para tirá-lo do cálculo, por exemplo uma sonda de ar ambiente.
   - **Etapas 2 a 4:** a menor máxima, o eixo X (menos 5 °C) e a temperatura de referência (menos 10 °C), com o tempo acima dela.
   - **Diagnóstico:** *Optimum Stoving* (cura ideal), *Zone Understoving* (subcura) ou *Zone Overstoving* (supercura), com o tempo mínimo e máximo ideal para aquela temperatura.
   - **Gráfico PMT** com o ponto marcado e **curvas de temperatura** de todos os termopares.
5. Clique em **Exportar resultados em PDF** para baixar um relatório de 2 páginas.
   O relatório traz o mesmo aviso legal da tela.
6. O seletor **Idioma**, no canto superior direito, troca a tela e o PDF entre português, inglês e espanhol.

**Botão "Carregar dados de exemplo":** carrega uma corrida simulada, útil para treinamento ou para testar a página sem um arquivo real.

**Aviso "fora da escala":** se o ponto cair fora dos eixos do gráfico, o marcador fica preso na borda e aparece um aviso amarelo. O diagnóstico continua sendo calculado com o valor real (veja a [seção 10](#10-limitações-conhecidas)).

---

## 2. Regra de cálculo

| Etapa | O que a página faz |
|---|---|
| 1 | Lista a **temperatura máxima** de cada termopar marcado. |
| 2 | Seleciona a **menor** dessas máximas. O termopar correspondente é o "mais frio". |
| 3 | **Eixo X** = menor máxima − **5 °C**. |
| 4 | **Temperatura de referência** = eixo X − **10 °C**. **Eixo Y** = tempo, em minutos, que o termopar mais frio ficou **acima** da referência. |

Com X e Y em mãos, a página compara Y com as duas curvas do gráfico escolhido, avaliadas na temperatura X:

- Y abaixo da curva inferior → **Zone Understoving** (subcura)
- Y entre as curvas → **Optimum Stoving** (cura ideal)
- Y acima da curva superior → **Zone Overstoving** (supercura)

**Detalhes de implementação:**

- `timeAbove(time, values, T)` soma os intervalos em que a curva está acima de `T`. Nos trechos em que a curva cruza `T`, a fração do intervalo é calculada por **interpolação linear**, então o resultado não depende de a leitura cair exatamente na referência.
- Leituras inválidas (termopar aberto, fora da faixa de −60 a 700 °C, ou o marcador `9e15` do Datapaq) viram `NaN` e são ignoradas.
- A regra é a **mesma** para Standard e Low Bake. Só mudam as curvas e os eixos do gráfico.

---

## 3. Gráficos PMT (dados das curvas)

Os gráficos ficam no objeto `CHARTS`, no início do script. Os pontos foram lidos das imagens originais dos gráficos PMT.

### Low Bake RDL Lining

- Eixo X: **195 a 210 °C** (383 a 410 °F), de 5 em 5 °C
- Eixo Y: **0 a 14 min**
- Curvas **retas por trechos** (`type: 'linear'`)

| °C | Curva inferior (min) | Curva superior (min) |
|---|---|---|
| 195 | 8,0 | 12,2 |
| 200 | 7,0 | (reta) |
| 205 | 6,4 | (reta) |
| 210 | 5,8 | 7,55 |

### Standard RDL Lining

- Eixo X: **220 a 265 °C** (428 a 509 °F), de 5 em 5 °C
- Eixo Y: **0 a 18 min**
- Curvas **suaves** (`type: 'spline'`): interpolação cúbica monótona (Fritsch–Carlson) entre os pontos. Ela não cria ondulações nem "barrigas" entre um ponto e outro.

| °C | Curva inferior (min) | Curva superior (min) |
|---|---|---|
| 220 | 9,4 | 16,2 |
| 225 | 8,0 | 13,95 |
| 230 | 6,85 | 12,2 |
| 235 | 5,7 | 10,5 |
| 240 | 4,7 | 9,0 |
| 245 | 3,85 | 7,5 |
| 250 | 3,15 | 6,1 |
| 255 | 2,55 | 5,0 |
| 260 | 2,05 | 4,15 |
| 265 | 1,8 | 3,4 |

**Funções envolvidas:**

- `curveAt(curva, T)` devolve o tempo da curva na temperatura `T`. Fora da faixa do gráfico, ela **prolonga em linha reta** o primeiro ou o último trecho.
- `lowerLimit(T)` e `upperLimit(T)` chamam `curveAt` para o gráfico ativo (`CH`).
- `drawPmtChart()` desenha o gráfico inteiro em SVG a partir de `CH`: grade, rótulos °C/°F, faixa verde da zona ideal, caixas de zona, marcador *Optimum Stoving* e as duas curvas.

---

## 4. Arquivos de entrada aceitos

### 4.1 `.paq` original do Datapaq (binário)

O `.paq` é um **arquivo composto OLE/CFB**, o mesmo formato de contêiner dos antigos `.doc` e `.xls`. A leitura acontece no navegador, sem biblioteca externa:

1. **`readCFB(buffer)`** lê o cabeçalho, a FAT, a DIFAT, a mini-FAT e o diretório, e devolve a lista de *streams* com uma função `read()`.
2. Só entram os streams chamados **`ProbeResult<N>`**. Os `ExtraProbeResult<N>` são sensores internos do registrador (temperatura interna, bateria) e ficam de fora.
3. Cada stream começa com `"ZLIB"` + 4 bytes de tamanho + dados zlib. **`inflateZ()`** descompacta com a API nativa `DecompressionStream('deflate')`.
4. Dentro do bloco descompactado, a partir do texto `CProbeResult`:
   - `+0`: número do canal (uint32) → vira o nome `TC<canal>`
   - `+24`: quantidade de leituras `n` (uint32)
   - `+28`: `n` valores `float64` little-endian, em **°C**
5. Depois dos valores vem `CSampleInterval` + `uint32` com o **intervalo de amostragem em milissegundos**. O arquivo de referência usa 5000 ms (5 s).
6. Valores acima de 1e6 (o Datapaq grava `9e15` para "sem leitura") viram `NaN`. Canais sem nenhuma leitura válida (sem termopar ligado) são descartados. O fim do registro sem leitura em nenhum canal é cortado.

Tudo isso fica em `parsePaqBinary()`.

### 4.2 Texto / CSV exportado (alternativa)

`parseFile()` aceita `.csv`, `.txt` e `.tsv` exportados pelo Insight ou por outro software:

- **Separador** detectado automaticamente: tabulação, `;` ou `,`.
- **Decimal:** com `;` ou tabulação, a vírgula é tratada como decimal (padrão brasileiro).
- **Cabeçalho:** a página procura o primeiro bloco de linhas numéricas e usa a linha anterior como nome das colunas.
- **Coluna de tempo:** formato `hh:mm:ss` ou `mm:ss`, ou uma coluna numérica com nome do tipo *time / tempo / hora / min*, ou a primeira coluna se for crescente. A virada da meia-noite é tratada. Sem coluna de tempo, vale o campo **Intervalo (s)**.
- Os seletores **Unidade de temperatura** (°C/°F) e **Coluna de tempo** (automático/segundos/minutos) valem **só para arquivos de texto**.

A escolha entre `parsePaqBinary` e `parseFile` é automática, feita por `isCFB()` (assinatura `D0 CF 11 E0`).

---

## 5. Estrutura do código

Tudo está em `index.html`: CSS no `<head>` e um `<script>` no fim do `<body>`. O script é dividido por comentários `/* ===== ... ===== */`, nesta ordem:

| Seção | Principais itens | Função |
|---|---|---|
| **IDIOMAS** | `I18N`, `LANG`, `t()`, `applyStatic()` | Textos em pt/en/es. `t(chave, {variáveis})` troca `{x}` pelo valor. `applyStatic()` atualiza todo elemento com `data-i18n` e o título. |
| **GRÁFICOS PMT** | `CHARTS`, `CH`, `monoTangents()`, `curveAt()`, `drawPmtChart()` | Definição e desenho dos gráficos Standard e Low Bake. |
| **LEITURA DO ARQUIVO** | `splitLine`, `detectDelimiter`, `makeNum`, `parseClock`, `looksBinary`, `parseFile` | Leitura de arquivos de texto/CSV. |
| **CÁLCULOS** | `maxOf`, `timeAbove`, `lowerLimit`, `upperLimit`, `sx`, `sy` | Regra de cálculo e conversão de °C/min para coordenadas do SVG. |
| **PAQ BINÁRIO** | `idxStr`, `inflateZ`, `isCFB`, `readCFB`, `parsePaqBinary` | Leitura do `.paq` original. |
| **INTERFACE** | `DATA`, `RAW`, `LAST`, `load()`, `render()`, `drawProfile()` | `load()` lê o arquivo e monta `DATA`. `render()` refaz a tela inteira (tabela, etapas, diagnóstico, ponto no gráfico, curvas) e guarda o resultado em `LAST`. |
| **DADOS DE EXEMPLO** | `exampleText()` | Gera uma corrida simulada em CSV com `;`. |
| **EVENTOS** | `readFile()`, arrastar/soltar, seletores | Liga os controles da tela. |
| **TIPO DE REVESTIMENTO** | botões `liningStd` / `liningLow` | Troca `CH`, salva no `localStorage` (`pmtLining`) e chama `render()`. |
| **EXPORTAR PDF** | `loadJsPDF()`, `svgToPng()`, `buildPdf()`, `pdfS()` | Monta e baixa o relatório. |

### Estado global

- `DATA = { time: [s...], probes: [{ name, values: [°C...], include, color, max, above }], binary?, interval? }`
- `RAW = { buf: ArrayBuffer, name }`: o arquivo original, guardado para reprocessar quando muda um seletor
- `CH`: o gráfico ativo (`CHARTS.low` ou `CHARTS.std`)
- `LAST`: o último resultado calculado (usado pelo PDF), ou `null`

### Fluxo

```
arquivo → readFile() → load(buf, nome)
        → isCFB ? parsePaqBinary : parseFile   → DATA
        → render()
             ├─ drawPmtChart()             (gráfico do revestimento ativo)
             ├─ máximas, termopar mais frio, X, referência, Y
             ├─ lowerLimit/upperLimit → diagnóstico
             ├─ ponto no gráfico (sx, sy) e aviso de escala
             ├─ LAST = {...}               (libera o botão PDF)
             └─ drawProfile()              (curvas de temperatura)
```

Qualquer mudança (termopar marcado/desmarcado, revestimento, idioma, unidade) chama `render()` de novo, ou `load()` quando o arquivo precisa ser relido.

### Dependências

- **Nenhuma para usar a página.**
- **jsPDF 2.5.1**, carregado do cdnjs **só quando o botão de PDF é clicado**: `https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js`

### Armazenamento no navegador (`localStorage`)

| Chave | Conteúdo |
|---|---|
| `pmtLang` | idioma escolhido (`pt`, `en`, `es`) |
| `pmtLining` | revestimento escolhido (`std`, `low`) |

---

## 6. Idiomas

- Os textos ficam em `I18N.pt`, `I18N.en` e `I18N.es`, com **as mesmas chaves** nos três.
- **Texto fixo no HTML:** use o atributo `data-i18n="chave"`. `applyStatic()` cuida do resto.
- **Texto montado no script:** use `t('chave', { x: valor })`.
- Números saem com vírgula decimal em pt/es e com ponto em en (função `f1`).
- Os nomes técnicos do gráfico (*Optimum Stoving*, *Zone Understoving*, *Zone Overstoving*, títulos dos gráficos) ficam em **inglês**, como nos gráficos originais. Em pt e es, o diagnóstico mostra a tradução entre parênteses.

**Para adicionar um texto:** crie a chave nos três idiomas. Se faltar em algum, `t()` usa o português.

---

## 7. Exportação em PDF

Ao clicar em **Exportar resultados em PDF**:

1. `loadJsPDF()` carrega o jsPDF do cdnjs (só na primeira vez).
2. `svgToPng()` converte os SVGs do gráfico PMT e das curvas em PNG, em escala 2x.
3. `buildPdf()` monta um A4 retrato:
   - **Página 1:** cabeçalho, arquivo, revestimento, leituras, faixa colorida com o diagnóstico, 4 quadros (eixo X, referência, eixo Y, faixa ideal), gráfico PMT e a regra aplicada.
   - **Página 2:** cálculo passo a passo, tabela de termopares (o mais frio destacado) e curvas de temperatura. Se houver muitos termopares, abre página nova.
   - **Aviso legal** logo abaixo do gráfico PMT, na página 1 (texto da chave `disc`, no idioma escolhido).
   - Rodapé em todas as páginas: "by Paulo Silva / Aratu" e "Página X de Y".
4. Nome do arquivo: `PMT_<LowBake|Standard>_<nome do .paq>_<AAAA-MM-DD>.pdf`
5. Download:
   - No **site, SharePoint ou arquivo local:** `doc.save()`, download normal do navegador.
   - Dentro do **claude.ai** (onde a página foi desenvolvida): a página usa a permissão de download do próprio claude.ai, que pede confirmação.

`pdfS()` troca os símbolos que as fontes padrão do PDF não têm (`≥`, `≤`, `−`, `→`, `…`).

Se o jsPDF não carregar (sem internet ou cdnjs bloqueado), a página mostra uma mensagem e sugere **Ctrl+P → Salvar como PDF**. Há regras `@media print` que escondem os controles na impressão.

---

## 8. Publicação

### GitHub Pages (atual)

- Repositório: `paulof19-bot/pmt-stoving-chart`, branch `main`, pasta `/ (root)`.
- **Para atualizar o site, basta substituir `index.html` na branch `main`.** O GitHub republica sozinho em 1 a 2 minutos (aba **Actions** → *pages build and deployment*).
- Depois de atualizar, recarregue a página com **Ctrl+F5** para não ver a versão em cache.
- Repositório **público**: qualquer pessoa com o link vê a página e o código, incluindo as curvas dos gráficos PMT.

### SharePoint (alternativa interna)

O SharePoint Online não abre `.html` direto no navegador. Para usar lá:

1. Renomeie `index.html` para `PMT-Stoving-Chart.aspx`. O conteúdo é o mesmo.
2. O admin libera *custom script* no site por 24 h (`Set-SPOSite <url> -DenyAddAndCustomizePages 0`).
3. Nesse período, um proprietário do site sobe o `.aspx` em *Ativos do Site*. O arquivo continua abrindo depois que a liberação expira.
4. Cada atualização do arquivo precisa de uma nova liberação.

---

## 9. Manutenção: tarefas comuns

### Ajustar ou adicionar um gráfico PMT

Edite o objeto `CHARTS`:

```js
novo:{key:'Novo', name:'Nome Do Revestimento', xmin:200, xmax:240, xstep:5, ymax:16, ystep:2,
  upper:{type:'spline', pts:[[200,14],[210,11],[220,8.5],[230,6.5],[240,5]]},
  lower:{type:'spline', pts:[[200,9],[210,7],[220,5.5],[230,4.2],[240,3.2]]},
  over:{t:225, m:13, w:150},   // caixa "Zone Overstoving": centro em °C e min, largura em px
  under:{t:210, m:3,  w:150},  // caixa "Zone Understoving"
  opt:{t:205, m:10}}           // marcador "Optimum Stoving"
```

- `type: 'linear'` liga os pontos com retas. `type: 'spline'` usa a curva suave.
- Os pontos precisam estar em **ordem crescente de temperatura**.
- Para um terceiro revestimento, crie também um botão `<input type="radio" name="lining" value="novo">` no bloco **Tipo de revestimento** do HTML.

### Mudar a regra (−5 °C / −10 °C)

Em `render()`, procure `tX=coldest.max-5; tRef=tX-10;`. Atualize também os textos `st3`, `st4` e `pdfNote` nos três idiomas.

### Alterar o aviso legal

O texto fica nas chaves `discTitle` e `disc` de `I18N` (pt, en, es). Ele aparece abaixo do gráfico PMT na tela e na página 1 do PDF. Altere nos três idiomas, e também no topo deste README.

### Mudar a faixa de leituras válidas

Em `parseFile()` e `parsePaqBinary()`, procure `v<-60||v>700`.

### Testar

- Abra `index.html` localmente e use **Carregar dados de exemplo**.
- Teste também com um `.paq` real, nos dois revestimentos e nos três idiomas.
- Abra o console do navegador (F12) e confira se não há erros.
- Gere o PDF e confira as duas páginas.

---

## 10. Limitações conhecidas

- **Fora da escala:** quando X fica fora da faixa do gráfico (Low Bake 195 a 210 °C, Standard 220 a 265 °C), o diagnóstico usa as curvas **prolongadas em linha reta**. É uma extrapolação, não um valor do gráfico original. A página mostra o aviso amarelo nesses casos.
- **Leitura das curvas:** os pontos foram lidos das imagens dos gráficos PMT, com precisão de cerca de ±0,1 min. Se houver uma tabela oficial, vale atualizar `CHARTS` com ela.
- **Formato `.paq`:** a leitura foi feita a partir de arquivos reais do Datapaq (Insight), mas o formato não é documentado publicamente. Se uma versão nova do software mudar a estrutura, a página avisa "Formato binário não reconhecido". Nesse caso, exporte em CSV pelo Insight.
- **Nomes dos termopares:** o `.paq` não guarda nomes próprios, então a página usa `TC1`, `TC2`, … pelo número do canal.
- **PDF:** precisa de internet na primeira vez para carregar o jsPDF.

---

by Paulo Silva / Aratu
