# Gerador de Canaletas, Trilhos DIN e Quadros Elétricos — Autodesk Inventor (iLogic)

Regra iLogic em VB.NET que gera, de forma paramétrica e automática:

- **Canaleta completa**: corpo (`.ipt`) + tampa (`.ipt`) + montagem (`.iam`), com rasgos laterais e corte nas extremidades (45°, 90° ou nenhum);
- **Trilho DIN** (`.ipt`) com furação configurável;
- **Quadro elétrico completo** (`.iam`): moldura de canaletas (45° em esquadro ou 90° reto), canaletas internas e trilhos DIN distribuídos por níveis.

Toda a entrada é feita por diálogos próprios (WinForms), com validação ao vivo, resumo antes de gerar e memória dos últimos valores usados.

> Testado no **Autodesk Inventor 2024**. A regra exige Inventor 2024 ou superior e templates métricos (mm).

![Inventor](https://img.shields.io/badge/Inventor-2024-blue)
![iLogic](https://img.shields.io/badge/iLogic-VB.NET-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Índice

- [Como funciona](#como-funciona)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
  - [Menu principal](#menu-principal)
  - [1. Criar Canaleta](#1-criar-canaleta)
  - [2. Criar Trilho DIN](#2-criar-trilho-din)
  - [3. Criar Quadro Elétrico](#3-criar-quadro-elétrico)
- [Tamanhos suportados](#tamanhos-suportados)
- [Arquivos gerados](#arquivos-gerados)
- [Pasta de saída](#pasta-de-saída)
- [Validações e segurança](#validações-e-segurança)
- [Preset (últimos valores usados)](#preset-últimos-valores-usados)
- [Log](#log)
- [Solução de problemas](#solução-de-problemas)
- [Limitações conhecidas](#limitações-conhecidas)
- [Estrutura do código](#estrutura-do-código)
- [Notas para quem for editar o código](#notas-para-quem-for-editar-o-código)

---

## Como funciona

1. Você escolhe o que gerar no menu (canaleta, trilho ou quadro).
2. Um diálogo único mostra todos os parâmetros, com **validação em tempo real**: valor fora da faixa, comprimento curto demais para o corte escolhido ou quadro que não comporta os níveis aparecem como erro na hora, e o botão **Gerar** fica desabilitado até corrigir.
3. Ao gerar, a regra:
   - avisa se algum arquivo de saída já existir, estiver aberto com alterações não salvas ou for referenciado por outra montagem aberta;
   - faz **backup** do conjunto de arquivos anterior e, se algo falhar no meio, **restaura tudo** (geração atômica: nunca sobra conjunto pela metade);
   - cria as peças a partir de templates métricos, com esboços de orientação explícita;
   - confere a **saúde do modelo** (features/restrições em erro) antes de salvar;
   - salva e abre o resultado final.

Convenções internas: a interface usa **milímetros**; a API do Inventor usa **centímetros** (a conversão é feita no código).

---

## Funcionalidades

- Diálogos WinForms com validação ao vivo e resumo antes de gerar;
- Preset dos últimos valores usados, persistente entre sessões;
- Corte 45° ou 90° (Superior/Inferior/Duplo) na canaleta, mutuamente exclusivos;
- Moldura do quadro em 45° esquadro, 90° horizontais por cima ou 90° verticais por cima;
- Validação dimensional do quadro (largura e altura mínimas calculadas);
- Geração atômica com backup e rollback automático em caso de erro;
- Fechamento seguro de documentos e montagens que referenciam as peças;
- Verificação de saúde do modelo antes de salvar;
- Log rotativo com stack completo dos erros.

## Requisitos

- **Autodesk Inventor 2024 ou superior** (a regra verifica a versão e aborta em versões anteriores).
- **Templates métricos** instalados: a regra procura templates com `(mm)` no nome (ex.: `Padrão (mm).ipt` / `Standard (mm).ipt` e equivalentes `.iam`). Se não encontrar, ela para com mensagem clara — não usa template imperial em silêncio.
- Permissão de escrita na pasta de saída (ver [Pasta de saída](#pasta-de-saída)).

---

## Instalação

A regra pode ser instalada como regra interna de um documento ou como regra externa (recomendado, para usar em qualquer montagem).

### Opção A — Regra externa (recomendado)

1. Salve o arquivo da regra (ex.: `GeradorCanaletas.txt`) numa pasta conhecida, por exemplo `Documentos\Inventor\iLogic`.
2. No Inventor, abra **Gerenciar → iLogic → Configuração do iLogic** (ou *Tools → Options → iLogic Configuration*).
3. Em **Diretórios de regras externas**, adicione a pasta onde salvou o arquivo.
4. Abra o navegador iLogic (**Gerenciar → iLogic → Navegador iLogic**), aba **Regras Externas**, clique com o botão direito na regra e escolha **Executar regra**. Se quiser, adicione um botão na faixa de opções pela personalização da interface.

### Opção B — Regra interna

1. Abra uma montagem qualquer (pode ser uma montagem vazia, ex.: `Montagem1`).
2. **Gerenciar → iLogic → Adicionar regra**, dê um nome (ex.: `GeradorCanaletas`).
3. Apague o conteúdo padrão do editor, cole o código completo da regra e salve.
4. Execute com **Executar regra** no navegador iLogic.

> **Importante ao colar o código:** cole o arquivo como texto puro, sem converter a codificação. O arquivo é distribuído em UTF-8 sem BOM. Não adicione `Module`/`Class` em volta do código nem `Imports` extras — a estrutura já é a que o iLogic espera (constantes depois do `Sub Main`, sintaxe compatível com VB 2012).

---

## Uso

### Menu principal

Ao executar a regra, abre o menu com três opções:

| Opção | O que gera |
|---|---|
| **1 — Criar Canaleta** | Corpo + tampa + montagem da canaleta |
| **2 — Criar Trilho DIN** | Peça do trilho |
| **3 — Criar Quadro Elétrico** | Montagem completa do quadro |

Cancelar (botão ou X da janela) encerra sem criar nada.

### 1. Criar Canaleta

Diálogo com os campos:

- **Canaleta**: tamanho no formato `largura x altura` em mm (ex.: `50x100` = 50 mm de largura, 100 mm de altura). Ver [Tamanhos suportados](#tamanhos-suportados).
- **Rasgo**: tipo dos rasgos laterais do corpo:
  - `Fechado` — rasgos fechados (janelas) nas laterais;
  - `Aberto` — rasgos abertos até a borda superior;
  - `Sem rasgos` — corpo liso.
- **Corte** nas extremidades (opções mutuamente exclusivas):
  - **45°** — chanfro nas duas pontas, para cantos em esquadro. O cateto do chanfro é a largura da canaleta.
  - **90°** — encaixe reto na tampa, com o **Tipo 90°**:
    - `Superior` — remove a aba superior nas duas pontas;
    - `Inferior` — remove a aba inferior;
    - `Duplo` — remove as duas abas.
  - **Nenhum** — pontas retas.
- **Comprimento**: de **50 a 10000 mm**. Aceita vírgula ou ponto decimal (`500,5` ou `500.5`). Para corte 45°, o comprimento precisa ser maior que `2 × largura + 10 mm`; para 90°, maior que 20 mm — o diálogo avisa na hora se não for.

O resumo no rodapé mostra a configuração completa antes de gerar. Comprimentos acima de **3000 mm** pedem confirmação extra, porque o padrão de rasgos gera centenas de ocorrências e pode demorar.

### 2. Criar Trilho DIN

- **Trilho DIN**: modelo (`35x7.5`, `35x15`, `15x5.5` ou `32x15`, largura x altura em mm).
- **Furação**:
  - `Passo 25 mm` / `Passo 50 mm` — furos repetidos no passo escolhido, com margens simétricas nas pontas (nenhum furo cai fora nem encosta na extremidade);
  - `Extremos (entalhes abertos nas pontas)` — entalhes abertos nas duas extremidades;
  - `Sem furação` — trilho liso.
- **Comprimento**: de **50 a 10000 mm**.

### 3. Criar Quadro Elétrico

Diálogo com os campos:

- **Canaleta** e **Rasgo**: tamanho e rasgo das canaletas da moldura e das internas.
- **Trilho DIN** e **Furação trilho**: modelo e furação dos trilhos de cada nível.
- **Moldura**: como os cantos da moldura externa fecham:
  - **45° esquadro** — horizontais e verticais com o comprimento total do quadro e chanfro de 45° nos cantos;
  - **90° horizontais por cima** — horizontais inteiras (largura total) cobrindo os cantos; verticais retas encaixadas entre elas, com comprimento `altura − 2 × largura da canaleta`;
  - **90° verticais por cima** — verticais inteiras (altura total) cobrindo os cantos; horizontais retas entre elas, com comprimento `largura − 2 × largura da canaleta`.
- **Largura** e **Altura** do quadro: de **500 a 10000 mm** cada.
- **Níveis**: quantidade de fileiras de trilho DIN, de **1 a 20**.

Como o quadro é montado:

- A moldura externa tem 4 canaletas (2 horizontais + 2 verticais) conforme o fechamento escolhido.
- Entre os níveis vai uma canaleta interna reta, com comprimento igual à largura interna (`largura − 2 × largura da canaleta`), encaixada entre as verticais.
- Cada nível tem um trilho DIN centrado no espaço livre do nível.
- Exemplo: quadro 600×800, 2 níveis, canaleta 50x50 → 7 ocorrências (4 da moldura + 1 interna + 2 trilhos).

Ocorrências na montagem: 4 da moldura + N trilhos + (N − 1) canaletas internas = **2N + 3** (2 níveis = 7; 3 níveis = 9).

O diálogo valida ao vivo: se a largura for pequena demais para a canaleta ou a altura não comportar os níveis pedidos, ele mostra o mínimo necessário e desabilita o **Gerar**.

> As canaletas internas do quadro são sempre retas (sem corte 45°/90°), independentemente da moldura.

---

## Tamanhos suportados

### Canaletas (largura x altura, mm)

```
30x30   30x40   30x50   30x60
40x30   40x40   40x50   40x60
50x30   50x40   50x50   50x60   50x75   50x100
60x30   60x40   60x50   60x60   60x75   60x100
75x40   75x50   75x60   75x75   75x100
100x50  100x60  100x75  100x100 100x125
```

### Trilhos DIN (largura x altura, mm)

```
35x7.5   35x15   15x5.5   32x15
```

Para adicionar um tamanho novo, basta incluí-lo na lista `TamanhosCanaletaSuportados()` (ou `ModelosTrilhoSuportados()`) no código — as dimensões são lidas da própria etiqueta (`50x100` → 5,0 × 10,0 cm), sem tabela duplicada. Confira antes se o perfil fecha bem no tamanho novo (paredes, lábios e rasgos têm medidas fixas em cm).

---

## Arquivos gerados

Os nomes carregam os parâmetros, para variantes diferentes **não** sobrescreverem umas às outras nem alterarem montagens de terceiros em silêncio.

### Canaleta

```
Corpo 50x100 500mm_Fechado_45.ipt
Tampa 50x100 500mm_Fechado_45.ipt
Canaleta 50x100 500mm_Fechado_45.iam
```

Sufixos: tipo de rasgo (`Fechado`, `Aberto`, `Semrasgos`) e corte (`45`, `90Superior`, `90Inferior`, `90Duplo`, `Reto`).

### Trilho

```
Trilho 35x7.5 500mm_Passo25mm.ipt
```

### Quadro

```
Corpo 50x50 600mm_45_Fechado.ipt          (horizontal da moldura)
Tampa 50x50 600mm_45_Fechado.ipt
Canaleta 50x50 600mm_45_Fechado.iam
Corpo 50x50 800mm_45_Fechado.ipt          (vertical da moldura)
...
Corpo 50x50 500mm_Fechado_Reto.ipt        (interna, entre níveis)
Trilho 35x7.5 500mm_Passo25mm.ipt
Quadro 600x800mm 2N Can50x50 Tri35x7.5_Fechado_Passo25mm_Mold45.iam
```

No fechamento 90°, os sufixos viram `_90H_` / `_90V_` nas peças e `_Mold90H` / `_Mold90V` no quadro, e o comprimento da peça que fica entre as outras já vem descontado no nome.

---

## Pasta de saída

A regra salva na seguinte ordem de preferência:

1. **Workspace do projeto ativo** do Inventor, numa subpasta `GeradorCanaletas`;
2. Se não houver projeto/workspace válido, **`Documentos\Inventor`**.

Se nenhum caminho absoluto puder ser determinado, a regra para com mensagem de erro em vez de salvar em lugar imprevisível.

---

## Validações e segurança

- **Confirmação de sobrescrita**: antes de gerar, lista arquivos existentes, abertos com alterações não salvas, somente leitura, caminhos longos demais e montagens abertas que referenciam as peças. Você confirma ou cancela — cancelar não altera nada.
- **Geração atômica**: backup do conjunto anterior antes de começar; em caso de erro no meio, os arquivos anteriores são restaurados e os parciais apagados.
- **Rollback de documentos**: documentos criados durante uma geração que falhou são fechados; documentos que já estavam abertos antes **não** são fechados.
- **Regeneração com o quadro aberto**: ao gerar de novo, a regra fecha primeiro as montagens abertas que referenciam as peças (ex.: o quadro anterior), para não travar em "documento em uso". Se alguma tiver alterações não salvas sem confirmação de descarte, ela avisa em vez de fechar.
- **Saúde do modelo**: antes de salvar, verifica features e restrições em estado de erro; modelo com erro de cálculo não é salvo como se estivesse bom.
- **Entrada numérica**: aceita `500,5`, `500.5` e `1.000,5`; rejeita notação científica, `NaN`/`Infinity` e valores ambíguos como `1.000` (peça para digitar `1000` ou `1000,5`). O valor é arredondado para 3 casas, então o nome do arquivo sempre bate com a geometria.

---

## Preset (últimos valores usados)

Cada diálogo reabre com os valores da última geração (tamanho, rasgo, corte, comprimento, moldura, dimensões do quadro etc.). O preset fica em:

```
%APPDATA%\GeradorCanaletas\ultimo_usado.txt
```

Apagar esse arquivo volta tudo aos padrões. Cancelar um diálogo **não** altera o preset.

---

## Log

Cada execução registra parâmetros e erros (com stack completo) em:

```
%TEMP%\gerador_canaletas.log
```

O log rotaciona sozinho ao passar de 1 MB (o anterior vira `gerador_canaletas.log.old`). Em caso de erro, a mensagem na tela indica o caminho do log — é o primeiro lugar para olhar.

---

## Solução de problemas

| Sintoma | Causa provável / solução |
|---|---|
| "Este gerador requer Inventor 2024 ou superior" | Versão antiga do Inventor. Atualize ou adapte a verificação de versão no `Sub Main`. |
| "Template métrico ... não encontrado" | Templates `(mm)` não instalados ou caminho de templates alterado. Instale/restaure os templates métricos nas opções de arquivo do Inventor. |
| Erros de compilação "Caractere inválido" em linhas com `$"..."` | Você está com uma versão antiga do código. O iLogic só aceita sintaxe **VB 2012**; strings interpoladas (`$"..."`) não compilam. Use a versão atual, que usa concatenação com `&`. |
| "A instrução não é válida em um namespace" nas constantes | Constantes antes do `Sub Main` ficam fora da classe da regra. Na versão atual elas ficam depois do `End Sub` do Main. Não mova o bloco para o topo nem envolva o código em `Module`/`Class`. |
| Erro mencionando `System.Drawing` | Versão antiga do código. A atual não depende de `System.Drawing` (o iLogic não referencia esse assembly). |
| "Não foi possível fechar o documento aberto" | Alguma montagem aberta referencia a peça e tem alterações não salvas. Salve ou feche essa montagem e tente de novo. |
| "Modelo com erro de cálculo em: ..." | Uma feature falhou ao regenerar (ex.: padrão de rasgos sem espaço). Confira os parâmetros (comprimento x tamanho da canaleta) e o log. |
| Diálogo apertado/cortado em monitor com escala alta | Os diálogos usam `AutoScaleMode.Dpi`. Se ainda assim apertar, ajuste as coordenadas dos controles no código (`MostrarDialogo*`). |
| Arquivos salvos em pasta inesperada | Verifique o workspace do projeto ativo; sem projeto, a regra usa `Documentos\Inventor`. Ver [Pasta de saída](#pasta-de-saída). |

---

## Limitações conhecidas

- **Tampa sobressaindo**: por projeto, a tampa é montada com offset `altura − 0,4 cm`, o que a faz sobressair cerca de **5 mm** além da altura nominal da canaleta e interferir com os lábios do corpo (efeito de encaixe). Se quiser a tampa rente, troque o offset para `alturaCanaletaCm - 0.9` no código (há um comentário `NOTA DE PROJETO` marcando o ponto).
- **Quadro com ocorrências fixas (grounded)**: as peças do quadro são posicionadas por matriz, sem restrições paramétricas. Regerar com outros parâmetros cria arquivos novos; não edite o quadro gerado esperando que ele acompanhe mudanças nas peças.
- **Tamanhos fora da lista** não são aceitos pela interface (ver [Tamanhos suportados](#tamanhos-suportados)).
- Comprimentos muito grandes (acima de 3000 mm) funcionam, mas o padrão de rasgos/furos pode deixar a regeneração lenta.

---

## Estrutura do código

O arquivo é uma regra única, organizada em seções:

| Seção | Conteúdo |
|---|---|
| `Sub Main` | Verifica a versão do Inventor e abre o menu |
| Constantes | Faixas, passos e medidas de encaixe (depois do Main, exigência do iLogic) |
| Fluxos (`ExecutarCriar*`) | Coletam parâmetros, montam caminhos, confirmam e disparam a geração |
| Diálogos WinForms (`MostrarDialogo*`, `MostrarMenuPrincipal`) | Interface com validação ao vivo, resumo e preset |
| Tabelas (`TamanhosCanaletaSuportados`, `ModelosTrilhoSuportados`) | Fonte única dos tamanhos; dimensões lidas da etiqueta |
| Infraestrutura | `ExecutarComSilentOperacao` (backup/rollback), `ConfirmarArquivosSaida`, `FecharSeAberto`, `SalvarDocumento`, `VerificarSaudeModelo`, log |
| Geometria (`CriarCanaletaCompleta`, `CriarPecaTrilho`, `AplicarCorte90Tampa`) | Esboços com orientação explícita, extrusões, padrões lineares e montagens |

Detalhes de implementação que valem saber:

- Esboços são criados com `AddWithOrientation` e planos/eixos de origem **por índice** (1 = YZ, 2 = XZ, 3 = XY), que são garantidos pela API — busca por nome poderia acertar um plano criado pelo usuário no template.
- Cortes atravessam a peça com extrusão simétrica, evitando face coplanar (causa clássica de falha booleana intermitente).
- O padrão linear usa `PatternSpacingTypeEnum.kDefault`, que é o espaçamento fixo entre ocorrências (não existe `kSpacing` nessa API).
- A contagem de rasgos/furos considera onde a primeira ocorrência termina e exige margem final igual à inicial, então nenhuma ocorrência cai fora da peça.

---

## Notas para quem for editar o código

O compilador do iLogic tem restrições próprias. Ao editar, respeite:

1. **Sintaxe VB 2012 no máximo**: nada de strings interpoladas (`$"..."`), `?.`, `NameOf` etc. Use concatenação com `&`.
2. **Constantes e declarações de classe depois do `Sub Main`**: instruções antes do Main ficam fora da classe da regra e geram erro de namespace.
3. **Não envolva o código em `Module`/`Class`**: `ThisApplication`, `InputListBox` etc. são membros da classe que o iLogic gera; um módulo próprio quebra o acesso a eles.
4. **`System.Drawing` não é referenciado** pelo iLogic: evite `Font`, `Color` etc. nos diálogos (use os padrões do WinForms).
5. Salve o arquivo em **UTF-8 sem BOM** para colar no editor de regras sem caracteres estranhos.

---

## Configuração e constantes

Constantes de layout no código (valores em cm, unidade da API, salvo indicação):

| Constante | Valor | Descrição |
|---|---|---|
| `COMPRIMENTO_MIN_MM` | 50 mm | Comprimento mínimo de canaleta/trilho |
| `COMPRIMENTO_MAX_MM` | 10000 mm | Comprimento máximo |
| `QUADRO_MIN_MM` | 500 mm | Largura/altura mínima do quadro |
| `COMPRIMENTO_ALERTA_MM` | 3000 mm | Acima disso, confirmação extra |
| `PASSO_FURO_CANALETA_CM` | 2,0 cm | Passo dos rasgos da canaleta |
| `PASSO_FURO_TRILHO_25_CM` / `_50_CM` | 2,5 / 5,0 cm | Passos de furação do trilho |
| `PROFUNDIDADE_FURO_TRILHO_CM` | 2,0 cm | Profundidade do furo do trilho |
| `ENCAIXE_PROFUNDIDADE_CM` | 1,0 cm | Profundidade do encaixe 90° |
| `ENCAIXE_LARGURA_ABAS_CM` | 0,2 cm | Espessura da aba removida no 90° |
| `ENCAIXE_FOLGA_CM` | 0,1 cm | Folga/margem dos cortes |

## Como funciona (técnico)

- **Esboços com orientação explícita** (`AddWithOrientation`), planos/eixos de origem por índice (1 = YZ, 2 = XZ, 3 = XY), sem depender da inferência do template.
- **Cortes que atravessam** com extrusão simétrica (`kSymmetricExtentDirection`), evitando face coplanar com a peça.
- **Padrão linear** com `PatternSpacingTypeEnum.kDefault` (espaçamento fixo entre ocorrências; não existe `kSpacing` nessa API) e contagem que garante margem final igual à inicial.
- **Rollback atômico**: fotografia dos documentos abertos, backup dos arquivos de saída em `%TEMP%`, restauração completa em caso de erro e fechamento apenas dos documentos criados na operação.
- **Saúde do modelo**: `HealthStatus` de features e restrições conferido antes de salvar.

## Contribuindo

- **Novo tamanho de canaleta**: acrescente a etiqueta em `TamanhosCanaletaSuportados()` e teste o perfil (paredes, lábios e rasgos têm medidas fixas).
- **Novo modelo de trilho**: acrescente em `ModelosTrilhoSuportados()` e o perfil correspondente em `CriarPecaTrilho`, incluindo a furação.
- **Reportar bug**: mensagem de erro exata, últimas linhas de `%TEMP%\gerador_canaletas.log`, parâmetros usados, versão do Inventor e print da geometria, se for visual.
- Respeite as [notas para quem for editar o código](#notas-para-quem-for-editar-o-código) — o compilador do iLogic é restrito.

## Licença

MIT. Use, modifique e distribua — sem garantia. Confira sempre o resultado gerado antes de fabricar.
