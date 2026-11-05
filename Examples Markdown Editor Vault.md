# Examples: Markdown Editor Vault

Sample files for the **Markdown Editor Vault** feature.

---

## `01-inline-formatting.md`

```markdown
# Teste: Formatacao Inline

%%
COMO TESTAR:
- Mova o cursor para FORA de cada elemento e verifique que os marcadores estao ocultos
- Mova o cursor para DENTRO de cada elemento e verifique que os marcadores aparecem
- As transicoes devem ser suaves (animacao CSS), sem pop-in/pop-out
- Nenhuma decoracao deve aparecer dentro de blocos de codigo
%%

## 1. Negrito

Texto normal **texto em negrito** texto normal.

Texto normal __negrito com underline__ texto normal.

**Negrito no inicio** da linha.

Fim da linha em **negrito**.

%%
ESPERADO:
- Cursor fora: ** ocultos, texto aparece em negrito (font-weight bold)
- Cursor dentro: ** visiveis com animacao suave, texto continua em negrito
- Ambas sintaxes (** e __) devem funcionar identicamente
%%

## 2. Italico

Texto normal *texto em italico* texto normal.

Texto normal _italico com underline_ texto normal.

*Italico no inicio* da linha.

Fim da linha em *italico*.

%%
ESPERADO:
- Cursor fora: * ocultos, texto aparece em italico (font-style italic)
- Cursor dentro: * visiveis com animacao suave
%%

## 3. Negrito + Italico

Texto ***negrito e italico*** texto normal.

Texto **_negrito e italico_** texto normal.

Texto *__negrito e italico__* texto normal.

%%
ESPERADO:
- Cursor fora: marcadores ocultos, texto aparece negrito E italico simultaneamente
- Cursor dentro: todos os marcadores visiveis
%%

## 4. Tachado (Strikethrough)

Texto normal ~~texto tachado~~ texto normal.

~~Tachado no inicio~~ da linha.

%%
ESPERADO:
- Cursor fora: ~~ ocultos, texto com line-through
- Cursor dentro: ~~ visiveis com animacao suave
%%

## 5. Codigo Inline

Texto normal `codigo inline` texto normal.

`Codigo no inicio` da linha.

Fim da linha em `codigo`.

Codigo com backtick duplo ``codigo com ` backtick`` dentro.

%%
ESPERADO:
- Cursor fora: backticks ocultos, texto em monospace com background colorido e border-radius
- Cursor dentro: backticks visiveis com animacao suave
- Backtick duplo deve funcionar para codigo contendo backtick
%%

## 6. Highlight

Texto normal ==texto destacado== texto normal.

==Highlight no inicio== da linha.

Fim da linha em ==highlight==.

%%
ESPERADO:
- Cursor fora: == ocultos, texto com background amarelo
- Cursor dentro: == visiveis com animacao suave
- Implementado via regex (nao via Lezer), verificar que funciona consistentemente
%%

## 7. Sequencias de Escape

Asteriscos escapados: \*nao e italico\*

Hashtag escapada: \# nao e heading

Underline escapado: \_nao e italico\_

Til escapado: \~\~nao e tachado\~\~

Barra escapada: \\ (barra invertida literal)

%%
ESPERADO:
- Cursor fora: \ (barra invertida) oculta, caractere escapado visivel como texto normal
- Cursor dentro: \ visivel
- O texto NAO deve ser formatado (nao deve ficar italico, negrito, etc.)
%%

## 8. Combinacoes na Mesma Linha

Este texto tem **negrito**, *italico*, ~~tachado~~, `codigo` e ==highlight== tudo junto.

**Negrito com *italico dentro* e mais negrito**.

~~Tachado com **negrito dentro** e mais tachado~~.

%%
ESPERADO:
- Cada elemento deve funcionar independentemente
- Mover o cursor sobre um elemento deve revelar apenas os marcadores DAQUELE elemento
- Os outros elementos na mesma linha devem permanecer em modo preview
%%

## 9. Formatacao Inline Dentro de Bloco de Codigo (Nao Deve Decorar)

```
**isto nao deve ficar negrito**
*isto nao deve ficar italico*
~~isto nao deve ficar tachado~~
`isto nao deve ter estilo de codigo inline`
==isto nao deve ficar highlighted==
```

%%
ESPERADO:
- NENHUMA formatacao inline deve ser aplicada dentro do bloco de codigo
- O bloco de codigo deve ser renderizado como widget com syntax highlighting
- isInsideBlockContext() deve impedir qualquer decoracao inline
%%

## 10. Edge Cases

Asterisco sozinho * no meio do texto.

Dois asteriscos ** sem fechar.

Marcadores vazios: **** e ~~~~ e ```` e ====.

Negrito com espacos: ** texto ** (nao deve formatar).

Formatacao em uma unica palavra: p**ar**cial e i*ta*lico parcial.

%%
ESPERADO:
- Marcadores nao fechados ou mal formados NAO devem ser formatados
- Marcadores vazios NAO devem criar formatacao
- Formatacao parcial de palavra DEVE funcionar (par em negrito dentro de "parcial")
%%

```

---

## `02-headings.md`

```markdown
# Teste: Headings

%%
COMO TESTAR:
- Mova o cursor para FORA da linha do heading e verifique que # esta oculto
- Mova o cursor para DENTRO da linha do heading e verifique que # aparece
- Verifique tamanhos e cores distintas por nivel
- Transicoes suaves (font-size animation para # marks)
%%

## 1. ATX Headings (H1 a H6)

# Heading 1 - Deve ser o maior (1.6em, bold)

## Heading 2 - Segundo maior (1.4em, bold)

### Heading 3 - Terceiro (1.2em, bold)

#### Heading 4 - Tamanho normal, bold

##### Heading 5 - Tamanho normal, bold

###### Heading 6 - Tamanho normal, bold

%%
ESPERADO:
- Cursor fora: # ocultos com animacao font-size, apenas texto do heading visivel
- Cursor dentro: # visiveis, espaco apos # incluido no range oculto
- H1: 1.6em, bold
- H2: 1.4em, bold
- H3: 1.2em, bold
- H4-H6: tamanho normal, bold
- Cada nivel deve ter cor distinta (CSS variables)
%%

## 2. Setext Headings

Heading 1 Setext
=================

Heading 2 Setext
-----------------

%%
ESPERADO:
- Cursor fora: linha de === ou --- oculta, texto estilizado como H1/H2
- Cursor dentro: linha de === ou --- visivel
- Mesmo estilo visual que ATX H1/H2 equivalentes
%%

## 3. Headings com Formatacao Inline

# Heading com **negrito**

## Heading com *italico*

### Heading com `codigo`

#### Heading com ~~tachado~~

##### Heading com ==highlight==

%%
ESPERADO:
- Formatacao inline deve funcionar DENTRO de headings
- Ao mover cursor para o heading, tanto # quanto marcadores inline devem aparecer
%%

## 4. Edge Cases

####### Sete hashtags (nao e heading valido)

#Sem espaco (nao e heading valido)

## Heading com espacos extras no final

##

%%
ESPERADO:
- 7+ hashtags: NAO deve ser formatado como heading
- Sem espaco apos #: NAO deve ser formatado como heading
- Espacos extras no final: deve funcionar normalmente
- ## vazio: deve funcionar como heading vazio
%%

```

---

## `03-lists.md`

```markdown
# Teste: Listas

%%
COMO TESTAR:
- Verifique que marcadores sao substituidos por widgets estilizados
- Mova o cursor para a linha e verifique que o marcador original aparece
- Teste interacao com checkboxes (click para toggle)
%%

## 1. Lista Nao Ordenada (Hifen)

- Item um
- Item dois
- Item tres

%%
ESPERADO:
- Cursor fora: "-" substituido por bullet estilizado (ponto)
- Cursor dentro: "-" original visivel
%%

## 2. Lista Nao Ordenada (Asterisco)

* Item um
* Item dois
* Item tres

%%
ESPERADO:
- Mesmo comportamento que hifen - marcador substituido por bullet
%%

## 3. Lista Nao Ordenada (Plus)

+ Item um
+ Item dois
+ Item tres

%%
ESPERADO:
- Mesmo comportamento que hifen e asterisco
%%

## 4. Lista Ordenada

1. Primeiro item
2. Segundo item
3. Terceiro item

%%
ESPERADO:
- Cursor fora: "1." substituido por widget estilizado mostrando o numero
- Cursor dentro: "1." original visivel
- Espaco apos marcador incluido no range de substituicao
%%

## 5. Lista Ordenada com Numeros Grandes

1. Primeiro
10. Decimo
100. Centesimo
1000. Milesimo

%%
ESPERADO:
- Numeros grandes devem funcionar corretamente
- Widget deve mostrar o numero correto
%%

## 6. Task List (Checkbox)

- [ ] Tarefa pendente
- [x] Tarefa completa
- [ ] Outra tarefa pendente

%%
ESPERADO:
- Cursor fora: [ ] ou [x] substituido por checkbox widget interativo
- Checkbox vazio para [ ], checkbox marcado para [x]
- INTERACAO: clicar no checkbox deve alternar entre [ ] e [x] no documento
- Hover state visivel no checkbox
%%

## 6b. Extended Task Statuses

- [ ] Todo (pendente)
- [x] Done (completa)
- [/] In Progress (em andamento)
- [-] Cancelled (cancelada)
- [?] Question (precisa esclarecimento)
- [>] Forwarded (delegada)
- [!] Important (alta prioridade)

%%
ESPERADO:
- Cada status deve ter estilo visual distinto
- [/] [?] [>] [!] sao status estendidos alem do padrao [ ] e [x]
- Todos devem funcionar como checkboxes interativos
%%

## 7. Listas Aninhadas

- Item nivel 1
  - Item nivel 2
    - Item nivel 3
      - Item nivel 4

1. Ordenada nivel 1
   1. Ordenada nivel 2
      1. Ordenada nivel 3

- Misturada nivel 1
  1. Ordenada nivel 2
     - Nao ordenada nivel 3
       - [x] Task nivel 4

%%
ESPERADO:
- Indentacao correta em cada nivel
- Cada nivel deve ter seu proprio marcador estilizado
- Listas misturadas (ordenada + nao ordenada + task) devem funcionar
%%

## 8. Lista com Conteudo Rico

- Item com **negrito** e *italico*
- Item com `codigo inline`
- Item com ~~tachado~~ e ==highlight==
- Item com [link](https://example.com)
- Item com [[wikilink]]

%%
ESPERADO:
- Toda formatacao inline deve funcionar dentro de itens de lista
- Marcadores do item devem ser independentes dos marcadores inline
%%

## 9. Lista com Multiplos Paragrafos

- Primeiro paragrafo do item.

  Segundo paragrafo do mesmo item (indentado com 2 espacos).

- Proximo item.

%%
ESPERADO:
- Paragrafo continuado deve manter a indentacao da lista
- Bullet visivel apenas na primeira linha do item
%%

## 10. Edge Cases

-
- Item apos item vazio
-Sem espaco (pode nao ser lista valida)

1) Parentese em vez de ponto (nao e lista valida em CommonMark)

%%
ESPERADO:
- Item vazio deve ser renderizado como item de lista
- Sem espaco apos marcador: comportamento pode variar
- Parentese: NAO deve ser lista valida
%%

```

---

## `04-blockquotes.md`

```markdown
# Teste: Blockquotes

%%
COMO TESTAR:
- Verifique borda esquerda + padding + background colorido
- Mova cursor para dentro/fora e verifique > visibilidade
- Teste niveis de aninhamento (ate 3 niveis com estilos distintos)
%%

## 1. Blockquote Simples

> Esta e uma citacao simples.

%%
ESPERADO:
- Cursor fora: ">" oculto, borda esquerda colorida + padding + background
- Cursor dentro: ">" visivel com animacao suave
%%

## 2. Blockquote Multi-Linha

> Primeira linha da citacao.
> Segunda linha da citacao.
> Terceira linha da citacao.

%%
ESPERADO:
- Todo o bloco deve ter estilo consistente (mesma borda/background)
- Cada linha deve ter seu ">" independentemente controlado pelo cursor
%%

## 3. Blockquote com Paragrafo Vazio

> Primeiro paragrafo.
>
> Segundo paragrafo apos linha vazia.

%%
ESPERADO:
- Linha vazia com ">" deve manter o estilo do blockquote
- Ambos paragrafos dentro do mesmo bloco visual
%%

## 4. Blockquotes Aninhados (2 Niveis)

> Nivel 1
>> Nivel 2

%%
ESPERADO:
- Nivel 1: primeiro estilo de background
- Nivel 2: segundo estilo de background (distinto)
- Bordas esquerdas acumuladas por nivel
%%

## 5. Blockquotes Aninhados (3 Niveis)

> Nivel 1
>> Nivel 2
>>> Nivel 3

%%
ESPERADO:
- Cada nivel com background distinto (ate 3 niveis suportados)
- Profundidade visual clara entre niveis
%%

## 6. Blockquote com Formatacao Inline

> Citacao com **negrito**, *italico*, `codigo`, ~~tachado~~ e ==highlight==.

> Citacao com [link](https://example.com) e [[wikilink]].

%%
ESPERADO:
- Toda formatacao inline deve funcionar dentro de blockquotes
- Marcadores inline independentes do marcador >
%%

## 7. Blockquote com Lista

> - Item 1
> - Item 2
> - Item 3

> 1. Primeiro
> 2. Segundo
> 3. Terceiro

%%
ESPERADO:
- Listas dentro de blockquotes devem funcionar normalmente
- Marcadores de lista substituidos por widgets mesmo dentro do blockquote
%%

## 8. Blockquote com Heading

> # Heading dentro de blockquote
>
> Texto normal apos heading.

%%
ESPERADO:
- Heading estilizado normalmente dentro do blockquote
- # oculto quando cursor fora
%%

## 9. Blockquote vs Callout

> Este e um blockquote normal.

> [!note] Este e um callout, NAO um blockquote.

%%
ESPERADO:
- Blockquote normal: estilo padrao de citacao
- Callout: NAO deve ser tratado como blockquote, deve ser tratado pelo callout plugin
- O blockquote plugin deve EXCLUIR callouts (linhas com [!type])
%%

## 10. Edge Cases

>Sem espaco apos > (deve funcionar mesmo assim?)

> > Espaco entre > > (aninhamento com espaco)

%%
ESPERADO:
- Verificar comportamento com/sem espaco apos >
- Verificar aninhamento com espaco entre marcadores
%%

```

---

## `05-callouts.md`

```markdown
# Teste: Callouts (Obsidian-style)

%%
COMO TESTAR:
- Verifique cor da borda esquerda por tipo
- Verifique titulo em negrito
- Teste callouts dobráveis: clique no chevron para expandir/colapsar
- Verifique que callouts NAO sao tratados como blockquotes
%%

## 1. Callout Note

> [!note] Titulo da Nota
> Conteudo da nota aqui.
> Segunda linha do conteudo.

%%
ESPERADO:
- Borda esquerda com cor especifica para "note"
- "Titulo da Nota" em negrito
- Marcador "> [!note]" oculto quando cursor fora
%%

## 2. Callout Tip

> [!tip] Dica Importante
> Esta e uma dica muito util.

%%
ESPERADO:
- Cor distinta de "note"
%%

## 3. Callout Warning

> [!warning] Atencao
> Cuidado com este comportamento.

%%
ESPERADO:
- Cor amarela/laranja para warning
%%

## 4. Callout Danger

> [!danger] Perigo
> Acao irreversivel.

%%
ESPERADO:
- Cor vermelha para danger
%%

## 5. Callout Bug

> [!bug] Bug Encontrado
> Descricao do bug aqui.

%%
ESPERADO:
- Cor especifica para bug
%%

## 6. Callout Example

> [!example] Exemplo
> Codigo de exemplo aqui.

%%
ESPERADO:
- Cor especifica para example
%%

## 7. Callout Quote

> [!quote] Citacao Famosa
> "Ser ou nao ser, eis a questao."

%%
ESPERADO:
- Cor especifica para quote
%%

## 8. Callout Info

> [!info] Informacao
> Informacao adicional aqui.

%%
ESPERADO:
- Cor especifica para info
%%

## 9. Callout Sem Titulo

> [!note]
> Callout sem titulo customizado.

%%
ESPERADO:
- Deve usar o tipo como titulo padrao ("Note")
- Conteudo deve aparecer normalmente
%%

## 10. Callout Dobravel - Comeca Expandido

> [!note]+ Clique para Colapsar
> Este conteudo esta visivel por padrao.
> Clique no chevron para esconder.

%%
ESPERADO:
- Chevron visivel (triangulo para baixo)
- Conteudo visivel por padrao
- INTERACAO: clicar no chevron deve colapsar o conteudo
- Chevron muda de direcao ao colapsar
%%

## 11. Callout Dobravel - Comeca Colapsado

> [!warning]- Clique para Expandir
> Este conteudo esta escondido por padrao.
> Clique no chevron para mostrar.

%%
ESPERADO:
- Chevron visivel (triangulo para direita)
- Conteudo OCULTO por padrao
- INTERACAO: clicar no chevron deve expandir o conteudo
%%

## 12. Callout com Formatacao Inline

> [!tip] Dica com **Negrito** e *Italico*
> Conteudo com `codigo`, ~~tachado~~ e ==highlight==.
> E tambem [links](https://example.com) e [[wikilinks]].

%%
ESPERADO:
- Toda formatacao inline deve funcionar dentro de callouts
%%

## 13. Callout com Lista

> [!example] Lista dentro de Callout
> - Item 1
> - Item 2
> - [x] Task completa
> - [ ] Task pendente

%%
ESPERADO:
- Listas devem funcionar dentro de callouts
- Checkboxes devem ser interativos
%%

## 14. Callouts Consecutivos

> [!note] Primeiro Callout
> Conteudo do primeiro.

> [!warning] Segundo Callout
> Conteudo do segundo.

> [!danger] Terceiro Callout
> Conteudo do terceiro.

%%
ESPERADO:
- Cada callout independente com sua propria cor
- Separacao visual clara entre callouts
%%

## 15. Callout Multi-Paragrafo

> [!info] Callout Longo
> Primeiro paragrafo do callout.
>
> Segundo paragrafo do callout.
>
> Terceiro paragrafo do callout.

%%
ESPERADO:
- Todos os paragrafos dentro do mesmo callout
- Linhas vazias com > mantêm o callout
%%

## 16. Edge Cases

> [!NOTA] Tipo em Maiusculas
> Deve funcionar com qualquer capitalizacao?

> [!custom] Tipo Customizado
> Tipo nao reconhecido - qual o comportamento?

> [!note] Callout com apenas uma linha

%%
ESPERADO:
- Verificar se tipos sao case-insensitive
- Verificar comportamento com tipos nao reconhecidos (deve usar estilo padrao?)
- Callout de uma linha deve funcionar
%%

```

---

## `06-links.md`

```markdown
# Teste: Links

%%
COMO TESTAR:
- Verifique que partes da sintaxe sao ocultas quando cursor fora
- Verifique cor azul e sublinhado
- Teste Cmd+Click para abrir URLs no browser
%%

## 1. Link Markdown Basico

Texto com [link para Google](https://www.google.com) no meio.

[Link no inicio](https://example.com) da linha.

Fim da linha com [link](https://example.com).

%%
ESPERADO:
- Cursor fora: "[" e "](url)" ocultos, apenas texto do link visivel em azul com sublinhado
- Cursor dentro: sintaxe completa visivel [texto](url)
- Cmd+Click: deve abrir URL no browser (verificar isSafeUrl)
%%

## 2. Link com Titulo

[Link com titulo](https://example.com "Titulo do Link")

%%
ESPERADO:
- Titulo deve ser incluido na parte oculta
- Mesmo comportamento visual que link basico
%%

## 3. Links de Referencia

Este e um [link de referencia][ref1] e outro [link][ref2].

[ref1]: https://example.com
[ref2]: https://example.org "Titulo"

%%
ESPERADO:
- Links de referencia estilizados como links normais
- Linhas de definicao ([ref]: url) devem ficar dimmed (classe .cm-lp-link-ref-def)
- Cursor fora: referencia oculta, texto visivel
%%

## 4. Autolinks

Link automatico: <https://www.google.com>

Email automatico: <user@example.com>

%%
ESPERADO:
- Cursor fora: < e > ocultos, URL/email estilizado como link
- Cursor dentro: < e > visiveis
%%

## 5. URLs Bare (Deteccao Automatica)

URL automatica: https://www.google.com

Outra URL: https://github.com/anthropics/claude-code

URL com path: https://example.com/path/to/page?query=value&other=123

%%
ESPERADO:
- URLs devem ser automaticamente detectadas e estilizadas como links (azul + sublinhado)
- Deteccao via regex (findExtendedAutolinkRanges)
- URLs dentro de Link/Autolink/Image nodes NAO devem ser re-decoradas
%%

## 6. Multiplos Links na Mesma Linha

Texto com [primeiro](https://a.com) e [segundo](https://b.com) e [terceiro](https://c.com) links.

%%
ESPERADO:
- Cada link independente
- Mover cursor sobre um link revela apenas os marcadores DAQUELE link
%%

## 7. Link com Formatacao Inline

[**Link em negrito**](https://example.com)

[*Link em italico*](https://example.com)

[`Link em codigo`](https://example.com)

[~~Link tachado~~](https://example.com)

%%
ESPERADO:
- Formatacao inline dentro do texto do link deve funcionar
- Ambos os estilos (link + formatacao) devem ser aplicados
%%

## 8. Links Quebrados / Invalidos

[Link sem URL]()

[Link com URL invalida](nao-e-url)

[Link com javascript](javascript:alert('xss'))

%%
ESPERADO:
- Link sem URL: pode ou nao ser estilizado
- URL invalida: verificar comportamento
- javascript: URLs: isSafeUrl() deve BLOQUEAR (seguranca XSS)
%%

## 9. Edge Cases

[](https://example.com) (texto vazio)

Colchetes [nao fechados

[Link com [colchetes] dentro](https://example.com)

Texto com URL nua sem protocolo: example.com (nao deve ser link)

%%
ESPERADO:
- Texto vazio: verificar se renderiza como link
- Colchetes nao fechados: NAO deve ser tratado como link
- URL sem protocolo: NAO deve ser auto-detectada
%%

```

---

## `07-wikilinks.md`

```markdown
# Teste: Wikilinks (Obsidian-style)

%%
COMO TESTAR:
- Verifique que [[ e ]] sao ocultos quando cursor fora
- Verifique cor roxa e sublinhado
- Teste click para navegacao
- Teste auto-complete ao digitar [[
%%

## 1. Wikilink Basico

Texto com [[nota-exemplo]] no meio.

[[nota-no-inicio]] da linha.

Fim da linha com [[nota-no-fim]].

%%
ESPERADO:
- Cursor fora: [[ e ]] ocultos, texto visivel em roxo com sublinhado
- Cursor dentro: [[ e ]] visiveis
- Click: deve abrir a nota (ou criar se nao existir)
%%

## 2. Wikilink com Texto de Exibicao

Texto com [[nota-real|Texto Exibido]] no meio.

[[caminho/longo/nota|Nome Curto]]

%%
ESPERADO:
- Cursor fora: mostra apenas "Texto Exibido", oculta "[[nota-real|"
- Cursor dentro: sintaxe completa visivel
- O pipe (|) e tudo antes dele devem ser ocultos
%%

## 3. Wikilink com Referencia a Heading

Link para heading: [[#Wikilink Basico]]

Link para heading em outra nota: [[outra-nota#Secao Importante]]

%%
ESPERADO:
- Cursor fora: [[ e ]] ocultos, texto do heading visivel
- Click: deve navegar para o heading (na mesma nota ou em outra)
%%

## 4. Wikilink com Referencia a Block ID

Link para bloco: [[#^block-123]]

Link para bloco em outra nota: [[outra-nota#^block-456]]

%%
ESPERADO:
- Cursor fora: [[ e ]] ocultos
- Click: deve navegar para o block ID
%%

## 5. Wikilink Embed de Imagem

![[imagem-teste.png]]

![[imagem-teste.png|300]]

![[imagem-teste.png|300x200]]

%%
ESPERADO:
- Imagem renderizada inline quando cursor fora
- Sintaxe visivel quando cursor dentro
- |300 define largura, |300x200 define largura e altura
- Se imagem nao existir: verificar fallback/erro
%%

## 6. Wikilink Embed de Nota

![[nota-para-embed]]

%%
ESPERADO:
- Cursor fora: conteudo da nota renderizado em container com borda e header
- Cursor dentro: sintaxe visivel
- Loading state: deve mostrar "Loading..." ate conteudo carregar
- Se nota nao existir: verificar fallback
%%

## 7. Wikilink Embed de Secao

![[nota-para-embed#Secao Especifica]]

![[nota-para-embed#^block-id]]

%%
ESPERADO:
- Apenas a secao/bloco referenciado deve ser renderizado
- Mesmo estilo visual de embed de nota completa
%%

## 8. Multiplos Wikilinks

Texto com [[primeiro]], [[segundo]] e [[terceiro]] wikilinks.

%%
ESPERADO:
- Cada wikilink independente
- Mover cursor sobre um revela apenas os marcadores daquele wikilink
%%

## 9. Wikilink com Formatacao

**[[nota-negrito]]**

*[[nota-italico]]*

%%
ESPERADO:
- Formatacao externa deve ser aplicada ao wikilink
%%

## 10. Auto-Complete de Wikilinks

%%
TESTE MANUAL:
1. Digite [[ no editor
2. Deve aparecer menu de auto-complete com sugestoes de notas
3. Selecione uma nota da lista
4. Wikilink deve ser completado automaticamente
5. Verifique que o menu desaparece apos selecao
%%

Comece a digitar aqui:

## 11. Edge Cases

[[]] (wikilink vazio)

[[ nota com espacos ]]

[[nota/com/subpastas]]

[[Nota com Acentuacao]]

%%
ESPERADO:
- Wikilink vazio: verificar comportamento
- Espacos extras: verificar se funciona
- Subpastas: deve resolver o caminho corretamente
- Acentuacao: deve funcionar normalmente
%%

```

---

## `08-images.md`

```markdown
# Teste: Imagens

%%
COMO TESTAR:
- Verifique que imagens sao renderizadas quando cursor fora
- Verifique que sintaxe aparece quando cursor dentro
- Teste diferentes formatos de tamanho
%%

## 1. Imagem Inline Basica

![Alt text da imagem](https://via.placeholder.com/200x100)

%%
ESPERADO:
- Cursor fora: imagem renderizada como <img>, sintaxe oculta
- Cursor dentro: sintaxe completa visivel ![alt](url)
- Alt text acessivel
%%

## 2. Imagem com Titulo

![Imagem com titulo](https://via.placeholder.com/200x100 "Titulo da Imagem")

%%
ESPERADO:
- Mesmo comportamento de imagem basica
- Titulo incluido na parte oculta
%%

## 3. Imagem com Tamanho (Sintaxe Obsidian)

![Imagem pequena|100](https://via.placeholder.com/200x100)

![Imagem media|300](https://via.placeholder.com/400x200)

![Imagem com dimensoes|200x150](https://via.placeholder.com/400x300)

%%
ESPERADO:
- |100: largura 100px
- |300: largura 300px
- |200x150: largura 200px, altura 150px
- Widget deve respeitar as dimensoes especificadas
%%

## 4. Imagem de Referencia

![Imagem de referencia][img-ref]

[img-ref]: https://via.placeholder.com/150x80

%%
ESPERADO:
- Imagem renderizada usando URL da definicao de referencia
- Linha de definicao dimmed
- resolveRefUrl() deve encontrar a definicao
%%

## 5. Wikilink Embed de Imagem

![[placeholder.png]]

![[placeholder.png|300]]

![[placeholder.png|300x200]]

%%
ESPERADO:
- Imagem do vault renderizada inline
- |300 define largura, |300x200 define largura e altura
- Se arquivo nao existir: verificar fallback/mensagem de erro
%%

## 6. Multiplas Imagens

![Primeira](https://via.placeholder.com/100x50) ![Segunda](https://via.placeholder.com/100x50)

%%
ESPERADO:
- Ambas imagens renderizadas
- Cada uma independente para controle de cursor
%%

## 7. Imagem como Link

[![Imagem clicavel](https://via.placeholder.com/100x50)](https://example.com)

%%
ESPERADO:
- Imagem dentro de link - verificar se renderiza corretamente
%%

## 8. Edge Cases

![](https://via.placeholder.com/100x50) (alt vazio)

![Imagem com URL invalida](nao-e-url-valida)

![Imagem com URL perigosa](javascript:alert('xss'))

![Alt text muito longo que deveria ser truncado ou quebrado em multiplas linhas para testar o comportamento](https://via.placeholder.com/100x50)

%%
ESPERADO:
- Alt vazio: imagem deve renderizar normalmente
- URL invalida: NAO deve renderizar imagem, verificar isSafeUrl()
- javascript URL: deve ser BLOQUEADA (seguranca)
- Alt longo: verificar como e tratado visualmente
%%

```

---

## `09-code-blocks.md`

```markdown
# Teste: Blocos de Codigo

%%
COMO TESTAR:
- Verifique que blocos sao substituidos por widgets com header + conteudo
- Verifique syntax highlighting por linguagem
- Teste botao de copiar (hover)
- Mova cursor para dentro do bloco e verifique que source aparece
%%

## 1. JavaScript

```js
function greet(name) {
  const message = `Hello, ${name}!`;
  console.log(message);
  return message;
}

// Arrow function
const add = (a, b) => a + b;

// Array methods
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(n => n * 2);
const sum = numbers.reduce((acc, n) => acc + n, 0);
```

%%
ESPERADO:
- Header com label "js"
- Botao de copiar visivel no hover
- Syntax highlighting: keywords (function, const, return), strings, template literals, comments
%%

## 2. TypeScript

```ts
interface User {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
}

type Status = 'active' | 'inactive' | 'pending';

async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return response.json();
}
```

%%
ESPERADO:
- Header com label "ts"
- Highlighting: interface, type, async, await, Promise, generics
%%

## 3. Python

```python
from typing import List, Optional
import asyncio

class DataProcessor:
    def __init__(self, data: List[int]):
        self.data = data
        self._cache: Optional[dict] = None

    async def process(self) -> dict:
        """Process data asynchronously."""
        results = await asyncio.gather(
            *[self._transform(item) for item in self.data]
        )
        return {"results": results, "count": len(results)}

    @staticmethod
    def _transform(value: int) -> int:
        return value ** 2 + 1

# List comprehension
squares = [x**2 for x in range(10) if x % 2 == 0]
```

%%
ESPERADO:
- Header com label "python"
- Highlighting: class, def, async, await, import, from, decorators (@)
%%

## 4. Rust

```rust
use std::collections::HashMap;

#[derive(Debug, Clone)]
struct Config {
    name: String,
    values: HashMap<String, i32>,
}

impl Config {
    fn new(name: &str) -> Self {
        Config {
            name: name.to_string(),
            values: HashMap::new(),
        }
    }

    fn get(&self, key: &str) -> Option<&i32> {
        self.values.get(key)
    }
}

fn main() {
    let mut config = Config::new("app");
    config.values.insert("port".to_string(), 8080);
    println!("{:?}", config);
}
```

%%
ESPERADO:
- Header com label "rust"
- Highlighting: use, struct, impl, fn, let, mut, macros, derive attributes
%%

## 5. CSS

```css
:root {
  --primary: #3b82f6;
  --bg: #1e1e2e;
}

.container {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: var(--bg);
}

.container > .item {
  flex: 1;
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  transition: all 0.2s ease;
}

@media (max-width: 768px) {
  .container {
    flex-direction: column;
  }
}
```

%%
ESPERADO:
- Header com label "css"
- Highlighting: seletores, propriedades, valores, variaveis, media queries
%%

## 6. HTML

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Teste</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div id="app" class="container">
    <h1>Hello World</h1>
    <p data-testid="greeting">Welcome!</p>
    <button onclick="handleClick()">Click me</button>
  </div>
  <script src="app.js"></script>
</body>
</html>
```

%%
ESPERADO:
- Header com label "html"
- Highlighting: tags, atributos, valores de atributos, DOCTYPE
%%

## 7. JSON

```json
{
  "name": "kokobrain",
  "version": "1.0.0",
  "dependencies": {
    "svelte": "^5.0.0",
    "codemirror": "^6.0.0"
  },
  "config": {
    "port": 3000,
    "debug": true,
    "tags": ["svelte", "tauri", null]
  }
}
```

%%
ESPERADO:
- Header com label "json"
- Highlighting: chaves, strings, numeros, booleans, null
%%

## 8. Bash / Shell

```bash
#!/bin/bash

# Variables
APP_NAME="kokobrain"
PORT=${PORT:-3000}

# Function
deploy() {
    echo "Deploying $APP_NAME..."
    npm run build
    if [ $? -eq 0 ]; then
        echo "Build successful!"
        rsync -avz dist/ server:/var/www/
    else
        echo "Build failed!" >&2
        exit 1
    fi
}

# Execute
deploy "$@"
```

%%
ESPERADO:
- Header com label "bash"
- Highlighting: shebang, variaveis, funcoes, if/then/else, comandos
%%

## 9. YAML

```yaml
name: CI Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    types: [opened, synchronize]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: pnpm install
      - name: Run tests
        run: pnpm test
        env:
          NODE_ENV: test
```

%%
ESPERADO:
- Header com label "yaml"
- Highlighting: chaves, valores, listas, blocos
%%

## 10. SQL

```sql
SELECT
    u.name,
    u.email,
    COUNT(p.id) AS post_count,
    MAX(p.created_at) AS last_post
FROM users u
LEFT JOIN posts p ON p.author_id = u.id
WHERE u.is_active = true
    AND u.created_at > '2024-01-01'
GROUP BY u.id, u.name, u.email
HAVING COUNT(p.id) > 5
ORDER BY post_count DESC
LIMIT 10;
```

%%
ESPERADO:
- Header com label "sql"
- Highlighting: keywords (SELECT, FROM, WHERE, etc.), strings, operadores
%%

## 11. Bloco Sem Linguagem

```
Texto sem syntax highlighting.
Apenas codigo monospacado.
Sem label no header.
```

%%
ESPERADO:
- Header SEM label de linguagem
- Texto em monospace sem highlighting
- Botao de copiar ainda deve funcionar
%%

## 12. Bloco de Codigo Indentado (4 espacos)

    function indentedCode() {
        return "indented";
    }
    const x = 42;

%%
ESPERADO:
- Deve ser renderizado como widget de bloco de codigo (Lezer CodeBlock)
- Sem label de linguagem no header
- Indentacao de 4 espacos/1 tab removida ao renderizar
%%

## 13. Botao de Copiar

```js
const textToCopy = "Hello, World!";
```

%%
TESTE MANUAL:
1. Passe o mouse sobre o bloco de codigo
2. Botao de copiar deve aparecer no canto
3. Clique no botao
4. Texto do codigo deve ser copiado para o clipboard
5. Verifique colando em outro lugar
%%

## 14. Formatacao Inline NAO Deve Funcionar Dentro de Codigo

```
**nao negrito** *nao italico* ~~nao tachado~~ `nao codigo inline` ==nao highlight==
[[nao wikilink]] [nao link](url) ![nao imagem](url)
$nao math$ %%nao comentario%%
```

%%
ESPERADO:
- NENHUMA formatacao inline dentro do bloco de codigo
- Tudo deve aparecer como texto literal
- isInsideBlockContext() impede decoracoes
%%

## 15. Edge Cases

```
Bloco de codigo com apenas uma linha
```

```js
```

````
Bloco com 4 backticks
````

%%
ESPERADO:
- Bloco de uma linha: deve funcionar normalmente
- Bloco vazio: verificar se renderiza widget vazio
- 4 backticks: deve funcionar como delimitador
%%

```

---

## `10-tables.md`

```markdown
# Teste: Tabelas (GFM)

%%
COMO TESTAR:
- Verifique que tabelas sao substituidas por widget HTML <table>
- Verifique alinhamento de colunas
- Mova cursor para dentro da tabela e verifique que source aparece
- Teste formatacao inline dentro de celulas
%%

## 1. Tabela Basica

| Nome | Idade | Cidade |
|------|-------|--------|
| Ana | 25 | Sao Paulo |
| Bruno | 30 | Rio de Janeiro |
| Carlos | 28 | Belo Horizonte |

%%
ESPERADO:
- Cursor fora: tabela renderizada como HTML <table> com bordas
- Linhas alternadas com cores diferentes
- Header (primeira linha) estilizado diferentemente
- Cursor dentro: source markdown visivel
%%

## 2. Alinhamento de Colunas

| Esquerda | Centro | Direita |
|:---------|:------:|--------:|
| texto | texto | texto |
| alinhado | alinhado | alinhado |
| a esquerda | ao centro | a direita |

%%
ESPERADO:
- Coluna 1: alinhada a esquerda (padrao com :---)
- Coluna 2: alinhada ao centro (com :---:)
- Coluna 3: alinhada a direita (com ---:)
%%

## 3. Tabela com Formatacao Inline

| Feature | Sintaxe | Resultado |
|---------|---------|-----------|
| Negrito | `**text**` | **text** |
| Italico | `*text*` | *text* |
| Codigo | `` `code` `` | `code` |
| Tachado | `~~text~~` | ~~text~~ |
| Link | `[text](url)` | [text](https://example.com) |

%%
ESPERADO:
- Formatacao inline deve funcionar dentro de celulas da tabela
- Cada celula renderizada com o estilo correto
%%

## 4. Tabela com Muitas Colunas

| Col 1 | Col 2 | Col 3 | Col 4 | Col 5 | Col 6 | Col 7 | Col 8 |
|-------|-------|-------|-------|-------|-------|-------|-------|
| a | b | c | d | e | f | g | h |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

%%
ESPERADO:
- Tabela deve se adaptar ou ter scroll horizontal
- Todas as colunas visiveis e alinhadas
%%

## 5. Tabela com Muitas Linhas

| ID | Item | Status |
|----|------|--------|
| 1 | Item A | Ativo |
| 2 | Item B | Inativo |
| 3 | Item C | Ativo |
| 4 | Item D | Pendente |
| 5 | Item E | Ativo |
| 6 | Item F | Inativo |
| 7 | Item G | Ativo |
| 8 | Item H | Pendente |
| 9 | Item I | Ativo |
| 10 | Item J | Inativo |

%%
ESPERADO:
- Todas as linhas renderizadas
- Linhas alternadas com cores diferentes
%%

## 6. Tabela com Celulas Vazias

| A | B | C |
|---|---|---|
| 1 | | 3 |
| | 5 | |
| 7 | 8 | 9 |

%%
ESPERADO:
- Celulas vazias devem ser renderizadas como celulas vazias
- Layout nao deve quebrar
%%

## 7. Tabela com Meta-Bind Input

| Propriedade | Valor |
|-------------|-------|
| Status | `INPUT[inlineSelect(todo, doing, done):status]` |
| Prioridade | `INPUT[inlineSelect(baixa, media, alta):prioridade]` |

%%
ESPERADO:
- Campos INPUT devem ser renderizados como dropdowns interativos dentro das celulas
- Selecionar um valor deve atualizar o frontmatter
%%

## 8. Tabela Minima

| A |
|---|
| 1 |

%%
ESPERADO:
- Tabela com uma unica coluna deve funcionar
%%

## 9. Edge Cases

| Header sem separador |
| conteudo |

| A | B |
|---|
| 1 | 2 | 3 |

%%
ESPERADO:
- Sem linha separadora: NAO deve ser tabela valida
- Numero inconsistente de colunas: verificar comportamento
%%

```

---

## `11-horizontal-rules.md`

```markdown
# Teste: Linhas Horizontais

%%
COMO TESTAR:
- Verifique que cada variante e substituida por widget <hr> estilizado
- Mova cursor para a linha e verifique que source aparece
%%

## 1. Tres Hifens

---

%%
ESPERADO:
- Cursor fora: linha horizontal estilizada (<hr> widget)
- Cursor dentro: --- visivel como texto
%%

## 2. Tres Asteriscos

***

%%
ESPERADO:
- Mesmo visual que tres hifens
%%

## 3. Tres Underlines

___

%%
ESPERADO:
- Mesmo visual que tres hifens
%%

## 4. Mais de Tres Caracteres

-----

*****

_____

%%
ESPERADO:
- Devem funcionar identicamente as versoes com 3 caracteres
%%

## 5. Com Espacos

- - -

* * *

_ _ _

%%
ESPERADO:
- Espacos entre caracteres devem funcionar (CommonMark spec)
%%

## 6. Linhas Horizontais entre Conteudo

Paragrafo acima da linha.

---

Paragrafo abaixo da linha.

%%
ESPERADO:
- Separacao visual clara entre os paragrafos
- Linha horizontal como divisor
%%

## 7. Edge Cases

--

**

__

%%
ESPERADO:
- Apenas 2 caracteres: NAO deve ser linha horizontal
- -- pode ser interpretado como setext heading underline (cuidado)
%%

```

---

## `12-footnotes.md`

```markdown
# Teste: Notas de Rodape

%%
COMO TESTAR:
- Verifique estilo superscript e cor azul nas referencias
- Verifique que definicoes tem marcador em bold azul
- Teste inline footnotes
%%

## 1. Referencia de Footnote

Este texto tem uma nota de rodape[^1] e outra aqui[^segunda].

[^1]: Esta e a definicao da primeira nota.
[^segunda]: Esta e a definicao da segunda nota.

%%
ESPERADO:
- [^1] e [^segunda]: superscript, cor azul, clicavel
- Definicoes: marcador [^1]: em bold azul
- Click na referencia: pode navegar para definicao
%%

## 2. Footnote Multi-Linha

Este texto tem uma nota complexa[^longa].

[^longa]: Esta e a primeira linha da nota.
    Esta e a segunda linha (indentada com 4 espacos).
    E a terceira linha.

%%
ESPERADO:
- Multiplas linhas indentadas fazem parte da mesma definicao
- Todas as linhas devem ser estilizadas como parte da footnote
%%

## 3. Inline Footnote

Este texto tem uma nota inline^[esta e a nota inline diretamente no texto] no meio.

Outra nota inline aqui^[com **formatacao** dentro].

%%
ESPERADO:
- Cursor fora: ^[ e ] ocultos, texto visivel como superscript
- Cursor dentro: sintaxe completa visivel
- Formatacao dentro da inline footnote deve funcionar
%%

## 4. Multiplas References

Texto com[^a] varias[^b] notas[^c] de rodape.

[^a]: Definicao A.
[^b]: Definicao B.
[^c]: Definicao C.

%%
ESPERADO:
- Cada referencia independente com superscript
- Cada definicao com marcador estilizado
%%

## 5. Edge Cases

Referencia sem definicao[^inexistente].

[^orphan]: Definicao sem referencia no texto.

%%
ESPERADO:
- Referencia sem definicao: verificar se ainda e estilizada
- Definicao orfã: verificar se ainda aparece estilizada
%%

```

---

## `13-comments.md`

```markdown
# Teste: Comentarios (Obsidian-style)

%%
COMO TESTAR:
- Verifique que comentarios sao completamente ocultos quando cursor fora
- Verifique que aparecem dimmed quando cursor dentro
%%

## 1. Comentario Inline

Texto visivel %%comentario oculto%% mais texto visivel.

Inicio da linha %%comentario%% fim da linha.

%%
ESPERADO:
- Cursor fora: comentario completamente oculto (display: none), texto ao redor flui normalmente
- Cursor dentro: comentario visivel mas dimmed (cor mais clara)
- %% marcadores visiveis quando cursor dentro
%%

## 2. Comentario de Bloco

%%
Este e um comentario de bloco.
Multiplas linhas de comentario.
Nada disto deve ser visivel.
%%

%%
ESPERADO:
- Cursor fora: bloco inteiro oculto (nenhum espaco ocupado)
- Cursor dentro: bloco visivel mas dimmed
%%

## 3. Comentario de Bloco Longo

%%
Linha 1 do comentario longo.
Linha 2 do comentario longo.
Linha 3 do comentario longo.
Linha 4 do comentario longo.
Linha 5 do comentario longo.
%%

%%
ESPERADO:
- Todo o bloco oculto quando cursor fora
- Ao mover cursor para dentro, todas as linhas visiveis
%%

## 4. Multiplos Comentarios Inline

Texto %%primeiro%% normal %%segundo%% mais texto %%terceiro%% fim.

%%
ESPERADO:
- Cada comentario independente
- Mover cursor sobre um revela apenas aquele comentario
%%

## 5. Comentario com Formatacao (NAO Deve Renderizar)

%%**negrito** *italico* `codigo` [[wikilink]]%%

%%
ESPERADO:
- Formatacao dentro de comentarios NAO deve ser renderizada
- Comentario e tratado como texto puro
%%

## 6. Comentarios Consecutivos

Texto entre

%%
Primeiro bloco de comentario.
%%

%%
Segundo bloco de comentario.
%%

mais texto.

%%
ESPERADO:
- Cada bloco independente
- Texto entre blocos visivel normalmente
%%

## 7. Edge Cases

%%comentario sem fechar

%% %% (comentario vazio)

Texto normal %% comentario no fim da linha

%%
ESPERADO:
- Comentario nao fechado: verificar comportamento (pode nao ser tratado como comentario)
- Comentario vazio: verificar se funciona
- Comentario no fim sem fechar: verificar comportamento
%%

```

---

## `14-block-references.md`

```markdown
# Teste: Block References

%%
COMO TESTAR:
- Verifique que ^block-id e oculto quando cursor fora
- Verifique que aparece dimmed quando cursor dentro
- Block IDs ficam no final da linha
%%

## 1. Block Reference Basico

Este paragrafo tem um block ID no final. ^block-001

%%
ESPERADO:
- Cursor fora: "^block-001" completamente oculto
- Cursor na linha: "^block-001" visivel mas dimmed
- Serve como ancora para ![[nota#^block-001]]
%%

## 2. Block Reference em Diferentes Contextos

Um paragrafo normal com referencia. ^ref-paragrafo

- Um item de lista com referencia ^ref-lista

> Uma citacao com referencia ^ref-citacao

| Tabela | Dados |
|--------|-------|
| celula | valor | ^ref-tabela

%%
ESPERADO:
- Block reference funciona em paragrafos, listas, blockquotes
- Sempre no final da linha
- Verificar se funciona em todos os contextos
%%

## 3. Multiplos Block References

Primeiro bloco. ^id-primeiro

Segundo bloco. ^id-segundo

Terceiro bloco. ^id-terceiro

%%
ESPERADO:
- Cada referencia independente
- Cada uma oculta/visivel baseada na posicao do cursor naquela linha
%%

## 4. Edge Cases

^id-no-inicio (block reference no inicio da linha)

Texto sem espaco antes do^id-sem-espaco

Texto com ^id com espacos no id

%%
ESPERADO:
- No inicio da linha: verificar se e detectado
- Sem espaco antes: verificar se e detectado
- Com espacos no ID: provavelmente NAO e valido
%%

```

---

## `15-hard-breaks.md`

```markdown
# Teste: Hard Line Breaks

%%
COMO TESTAR:
- Verifique que indicador de quebra de linha aparece
- Dois metodos: 2+ espacos no final ou \ no final
%%

## 1. Trailing Spaces (2+ espacos)

Esta linha tem dois espacos no final.
E esta e a proxima linha (deve ser quebra de linha, nao paragrafo novo).

Esta tem tres espacos.
Proxima linha.

%%
ESPERADO:
- Cursor fora: espacos substituidos por indicador visual (simbolo de seta para baixo)
- Widget HardBreakWidget mostra simbolo de quebra de linha
- A quebra e <br>, nao um novo paragrafo
%%

## 2. Backslash no Final da Linha

Esta linha termina com barra invertida.\
E esta e a proxima linha.

%%
ESPERADO:
- Cursor fora: \ substituido pelo mesmo indicador visual de quebra
- CommonMark 6.7 spec compliance
%%

## 3. Comparacao: Hard Break vs Paragrafo

Linha com hard break (2 espacos)
Proxima linha (mesmo paragrafo, so quebra de linha).

Linha com paragrafo novo.

Proxima linha (novo paragrafo, com espaco vertical entre eles).

%%
ESPERADO:
- Hard break: linhas juntas, sem espaco vertical extra
- Novo paragrafo: espaco vertical entre paragrafos
%%

## 4. Multiplos Hard Breaks Consecutivos

Primeira linha
Segunda linha
Terceira linha
Quarta linha

%%
ESPERADO:
- Cada quebra tem seu indicador
- Todas as linhas em sequencia sem espaco extra
%%

## 5. Edge Cases

Um espaco no final (NAO e hard break).
Proxima linha.

Linha normal sem espacos extras.
Proxima linha (soft wrap, sem quebra forcada).

%%
ESPERADO:
- 1 espaco: NAO deve gerar hard break (precisa de 2+)
- Sem espacos: soft wrap normal do editor
%%

```

---

## `16-math.md`

```markdown
# Teste: Formulas Matematicas (KaTeX)

%%
COMO TESTAR:
- Verifique que formulas sao renderizadas por KaTeX
- Inline: renderizado inline no texto
- Block: renderizado centralizado
- Mova cursor para dentro e verifique que source aparece
%%

## 1. Math Inline Basica

A formula $E = mc^2$ e famosa.

O teorema de Pitagoras: $a^2 + b^2 = c^2$.

Area do circulo: $A = \pi r^2$.

%%
ESPERADO:
- Cursor fora: $ ocultos, formula renderizada por KaTeX inline
- Cursor dentro: $ visiveis, formula em texto puro
- Renderizado no fluxo do texto (inline)
%%

## 2. Math Inline com Operacoes

Soma: $\sum_{i=1}^{n} x_i$

Integral: $\int_{0}^{\infty} e^{-x} dx$

Fracao: $\frac{a}{b}$

Raiz quadrada: $\sqrt{x^2 + y^2}$

%%
ESPERADO:
- Cada formula renderizada corretamente com simbolos matematicos
- Subscripts e superscripts posicionados corretamente
%%

## 3. Math Inline com Matrizes e Vetores

Vetor: $\vec{v} = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$

Produto escalar: $\vec{a} \cdot \vec{b} = \sum_{i} a_i b_i$

%%
ESPERADO:
- Vetores e matrizes renderizados corretamente
%%

## 4. Math Block Basico

$$
E = mc^2
$$

%%
ESPERADO:
- Cursor fora: $$ linhas ocultas, formula renderizada centralizada
- Cursor dentro: $$ e formula em texto puro
- Formula em display mode (maior, centralizada)
%%

## 5. Math Block Complexo

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

%%
ESPERADO:
- Integral grande renderizada com limites em cima e embaixo
%%

## 6. Math Block com Alinhamento

$$
\begin{aligned}
f(x) &= x^2 + 2x + 1 \\
&= (x + 1)^2
\end{aligned}
$$

%%
ESPERADO:
- Multiplas linhas alinhadas pelo &
- Cada linha da equacao posicionada corretamente
%%

## 7. Math Block - Matriz

$$
A = \begin{bmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{bmatrix}
$$

%%
ESPERADO:
- Matriz com colchetes renderizada corretamente
- Elementos alinhados em grid
%%

## 8. Math Block - Sistema de Equacoes

$$
\begin{cases}
x + y = 10 \\
2x - y = 5
\end{cases}
$$

%%
ESPERADO:
- Chave grande a esquerda
- Equacoes empilhadas
%%

## 9. Simbolos Gregos e Especiais

Letras gregas: $\alpha, \beta, \gamma, \delta, \epsilon, \theta, \lambda, \mu, \sigma, \omega$

Maiusculas: $\Gamma, \Delta, \Theta, \Lambda, \Sigma, \Omega$

Operadores: $\pm, \times, \div, \neq, \leq, \geq, \approx, \equiv, \sim$

Setas: $\rightarrow, \leftarrow, \Rightarrow, \Leftarrow, \leftrightarrow$

%%
ESPERADO:
- Todos os simbolos renderizados corretamente
%%

## 10. Math com Erro de Sintaxe

$\frac{1}{$ (fracao nao fechada)

$$
\begin{matrix}
sem fechar
$$

%%
ESPERADO:
- Erro KaTeX: texto vermelho de erro deve aparecer em vez da formula
- NAO deve crashar o editor
%%

## 11. Math Inline vs Cifrao Normal

O preco e $100 e o desconto e $50.

Texto com $ sozinho no meio.

%%
ESPERADO:
- $ seguido de numero SEM $ de fechamento: NAO deve ser interpretado como math
- $ sozinho: NAO deve criar bloco math
- Verificar heuristica de deteccao de math vs texto normal
%%

## 12. Edge Cases

$$$$

$$ formula na mesma linha $$

Math inline vazio: $$

%%
ESPERADO:
- $$ vazio: verificar comportamento
- $$ na mesma linha: verificar se e tratado como block ou inline
%%

```

---

## `17-mermaid.md`

```markdown
# Teste: Diagramas Mermaid

%%
COMO TESTAR:
- Verifique que diagramas sao renderizados como SVG
- Header deve mostrar "mermaid"
- Mova cursor para dentro e verifique que source aparece
- Teste diferentes tipos de diagrama
%%

## 1. Flowchart (graph TD)

```mermaid
graph TD
    A[Inicio] --> B{Decisao}
    B -->|Sim| C[Acao 1]
    B -->|Nao| D[Acao 2]
    C --> E[Fim]
    D --> E
```

%%
ESPERADO:
- Diagrama de fluxo renderizado como SVG
- Nos com formas diferentes (retangulo, losango)
- Setas com labels
- Header com "mermaid"
%%

## 2. Flowchart (graph LR)

```mermaid
graph LR
    A[Input] --> B[Process]
    B --> C[Output]
    C --> D{Valid?}
    D -->|Yes| E[Save]
    D -->|No| A
```

%%
ESPERADO:
- Fluxo da esquerda para a direita (horizontal)
%%

## 3. Sequence Diagram

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend
    participant B as Backend
    participant D as Database

    U->>F: Click button
    F->>B: API Request
    B->>D: Query
    D-->>B: Results
    B-->>F: JSON Response
    F-->>U: Update UI
```

%%
ESPERADO:
- Diagrama de sequencia com participantes no topo
- Setas entre participantes
- Labels nas setas
%%

## 4. Class Diagram

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound()
    }
    class Dog {
        +String breed
        +fetch()
    }
    class Cat {
        +String color
        +purr()
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

%%
ESPERADO:
- Diagrama de classes com caixas
- Atributos e metodos listados
- Setas de heranca
%%

## 5. Pie Chart

```mermaid
pie title Distribuicao de Linguagens
    "JavaScript" : 40
    "TypeScript" : 30
    "Python" : 20
    "Rust" : 10
```

%%
ESPERADO:
- Grafico de pizza com fatias proporcionais
- Titulo visivel
- Cores distintas por fatia
%%

## 6. State Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading : fetch
    Loading --> Success : resolve
    Loading --> Error : reject
    Success --> Idle : reset
    Error --> Loading : retry
    Error --> Idle : dismiss
```

%%
ESPERADO:
- Diagrama de estados com transicoes
- Estado inicial marcado com [*]
%%

## 7. Mermaid com Erro de Sintaxe

```mermaid
graph TD
    A --> B --> C
    invalid syntax here %%%
```

%%
ESPERADO:
- Erro visivel em vermelho (mensagem de erro do Mermaid)
- NAO deve crashar o editor
%%

## 8. Mermaid Vazio

```mermaid
```

%%
ESPERADO:
- Verificar comportamento com bloco mermaid vazio
%%

```

---

## `18-frontmatter.md`

```markdown
---
title: Teste de Frontmatter
tags:
  - teste
  - manual
  - markdown
created: 2024-01-15
modified: 2024-06-20
author: Diego
status: active
priority: 3
draft: true
category: documentation
---

# Teste: Frontmatter (YAML Properties)

%%
COMO TESTAR:
- Verifique que o frontmatter acima e renderizado como painel "Properties"
- Verifique contagem de propriedades no badge
- Verifique icones por tipo de propriedade
- Verifique que tags aparecem como pills
- O frontmatter NUNCA deve ser mostrado como source no live preview
%%

## Descricao do Frontmatter Acima

%%
ESPERADO:
- Widget "Properties" substituindo o bloco YAML
- Badge mostrando quantidade de propriedades
- Propriedade "title": string normal
- Propriedade "tags": array de tags como pills com botao X
- Propriedade "created": icone de relogio (tipo date)
- Propriedade "modified": icone de relogio
- Propriedade "author": string normal
- Propriedade "status": string normal
- Propriedade "priority": numero
- Propriedade "draft": boolean
- Propriedade "category": string normal
- O gutter deve ter marcadores ocultos para linhas internas do frontmatter
%%

## Interacao com Properties Panel

%%
TESTE MANUAL:
1. O painel de propriedades deve estar sincronizado com o frontmatter
2. Alterar uma propriedade no painel deve atualizar o YAML
3. Alterar o YAML diretamente deve atualizar o painel
4. Adicionar/remover tags deve funcionar via pills com X
%%

## Verificacoes Adicionais

%%
ESPERADO:
- Frontmatter so e valido no INICIO do documento
- Deve comecar na primeira linha com ---
- Deve terminar com ---
- Propriedades desconhecidas devem ser exibidas normalmente
%%

```

---

## `19-meta-bind.md`

```markdown
---
status: todo
prioridade: media
categoria: geral
fase: planejamento
---

# Teste: Meta-Bind

%%
COMO TESTAR:
- Verifique que INPUT fields sao renderizados como dropdowns interativos
- Verifique que button blocks sao renderizados como botoes clicaveis
- Teste interacao: mudar select deve atualizar frontmatter
%%

## 1. Inline Select Basico

Status atual: `INPUT[inlineSelect(todo, doing, done):status]`

%%
ESPERADO:
- Cursor fora: dropdown renderizado mostrando valor atual do frontmatter (status)
- Cursor dentro: sintaxe visivel
- INTERACAO: selecionar outro valor deve atualizar a propriedade "status" no frontmatter
- Se propriedade nao existir: deve ser criada automaticamente
%%

## 2. Multiplos Inline Selects

Prioridade: `INPUT[inlineSelect(baixa, media, alta, critica):prioridade]`

Categoria: `INPUT[inlineSelect(geral, bug, feature, docs):categoria]`

Fase: `INPUT[inlineSelect(planejamento, desenvolvimento, teste, concluido):fase]`

%%
ESPERADO:
- Cada dropdown independente
- Cada um vinculado a sua propriedade no frontmatter
- Mudar um nao deve afetar os outros
%%

## 3. Inline Select em Tabela

| Campo | Valor |
|-------|-------|
| Status | `INPUT[inlineSelect(todo, doing, done):status]` |
| Prioridade | `INPUT[inlineSelect(baixa, media, alta):prioridade]` |

%%
ESPERADO:
- Dropdowns funcionais dentro de celulas de tabela
- Tabela deve acomodar o tamanho do dropdown
%%

## 4. Button Block - Estilo Default

```meta-bind-button
label: Botao Default
style: default
actions:
  - type: updateMetadata
    prop: status
    value: doing
```

%%
ESPERADO:
- Cursor fora: botao renderizado com estilo default
- Cursor dentro: YAML visivel
- INTERACAO: clicar deve executar a acao (atualizar status para "doing")
%%

## 5. Button Block - Estilo Primary

```meta-bind-button
label: Marcar como Concluido
style: primary
actions:
  - type: updateMetadata
    prop: status
    value: done
```

%%
ESPERADO:
- Botao com estilo primary (cor de destaque)
%%

## 6. Button Block - Estilo Destructive

```meta-bind-button
label: Resetar Status
style: destructive
actions:
  - type: updateMetadata
    prop: status
    value: todo
```

%%
ESPERADO:
- Botao com estilo destructive (cor vermelha/perigosa)
%%

## 7. Button Block - Estilo Plain

```meta-bind-button
label: Botao Simples
style: plain
actions:
  - type: updateMetadata
    prop: prioridade
    value: baixa
```

%%
ESPERADO:
- Botao com estilo plain (minimalista)
%%

## 8. Button Block com YAML Invalido

```meta-bind-button
label: Botao com erro
invalid yaml content here
  - missing proper structure
```

%%
ESPERADO:
- Widget de erro deve aparecer em vez do botao
- Mensagem de erro visivel indicando YAML invalido
- NAO deve crashar o editor
%%

## 9. Number Input

Score: `INPUT[number():score]`

%%
ESPERADO:
- Cursor fora: input numerico renderizado
- Aceita apenas numeros
- Atualiza propriedade "score" no frontmatter
%%

## 10. Date Input

Data: `INPUT[date():data_entrega]`

%%
ESPERADO:
- Cursor fora: date picker renderizado (formato YYYY-MM-DD)
- Atualiza propriedade "data_entrega" no frontmatter
%%

## 11. Toggle / Boolean Input

Arquivado: `INPUT[toggle():arquivado]`

Ativo: `INPUT[boolean():ativo]`

%%
ESPERADO:
- Cursor fora: checkbox/switch renderizado
- Toggle: true/yes/1/on (case-insensitive) = checked
- Atualiza propriedade no frontmatter como true/false
%%

## 12. Option Labels (Value/Label Syntax)

Humor: `INPUT[inlineSelect(option(1, muito ruim), option(2, ruim), option(3, ok), option(4, bom), option(5, otimo)):humor]`

%%
ESPERADO:
- Dropdown mostra labels (muito ruim, ruim, ok, bom, otimo)
- Valor armazenado no frontmatter e numerico (1-5)
%%

## 13. Button - Open Action

```meta-bind-button
label: Abrir Projeto
style: primary
action:
  type: open
  link: "[[project-kokobrain]]"
```

%%
ESPERADO:
- A button that opens the note "project-kokobrain" (or focuses its tab when it is already open)
%%

## 14. Button - Create Note Action

```meta-bind-button
label: Nova Ideia
style: default
action:
  type: createNote
  fileName: Nova Ideia
  folderPath: Inbox
```

%%
ESPERADO:
- Botao que cria "Inbox/Nova Ideia.md" e abre
%%

## 14a. Button - Open View Action

```meta-bind-button
label: Abrir Projetos
action:
  type: openView
  path: _system/views/Projects.view
```

```meta-bind-button
label: Not a view
action:
  type: openView
  path: Projects.md
```

%%
ESPERADO:
- The first button opens `_system/views/Projects.view` as a click on its row under Views does; this example vault has no such file, so clicking it shows an error message and opens nothing
- The second block renders an inline error instead of a button: `Invalid button: openView needs a .view path`
%%

## 15. Button - Multiple Actions Chain

```meta-bind-button
label: Finalizar e Arquivar
style: destructive
tooltip: Marca como done e arquiva
actions:
  - type: updateMetadata
    prop: status
    value: done
  - type: updateMetadata
    prop: arquivado
    value: true
```

%%
ESPERADO:
- Botao executa duas acoes em sequencia
- Tooltip aparece no hover
%%

## 16. Button - Reset Status

```meta-bind-button
label: Reset
action:
  type: updateMetadata
  prop: status
  value: todo
```

%%
ESPERADO:
- A button that sets status back to "todo"
- `id` and `hidden` (Obsidian Meta Bind's inline buttons and hidden blocks) are not supported: a button ignores those keys and renders as usual
%%

## 17. Edge Cases

Inline select com propriedade inexistente: `INPUT[inlineSelect(a, b, c):propriedade_nova]`

%%
ESPERADO:
- Propriedade deve ser criada no frontmatter ao selecionar um valor
- Dropdown deve mostrar vazio/default inicialmente
%%

Tipo desconhecido com opcoes (fallback para select): `INPUT[customType(x, y, z):campo_custom]`

%%
ESPERADO:
- Tipo nao reconhecido com opcoes deve renderizar como inline select
%%

```

---

## `20-collection.md`

```markdown
# Test: Collection (Data Query Blocks)

%%
COMO TESTAR:
- Every block reads only notes in this folder (filter `file.folder.contains("/markdown-editor-vault")`), so it lists the same notes whether this folder is its own vault or nested in a large one
- The rows come from the fake data notes in `data/` (bug-*, task-*, project-*, meeting-*, daily-*) plus the test notes of this folder with frontmatter (18-frontmatter: active, 19-meta-bind: todo, 21-combined-stress: active)
- The counts below assume this folder holds only its own files: 39 notes (24 test notes + 15 in `data/`)
- Renaming this folder breaks the filter (a collection filter cannot refer to the note's own folder)
- Verifique que blocos collection sao renderizados como tabelas interativas
- Verifique loading state e error state
- Teste click em linhas para abrir notas
- Cursor dentro do bloco: mostra YAML raw
- Cursor fora do bloco: mostra tabela renderizada
%%

## 1. Query Basica (Todas as Notas)

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: All Notes
    order:
      - file.name
      - status
      - priority
      - tags
```

%%
ESPERADO:
- Cursor fora: tabela interativa com as 39 notas desta pasta (24 notas de teste + 15 em data/)
- Header mostra "All Notes (39)"
- Sem rodape "Showing 50 of N" (o limite padrao e 50 linhas)
- Status/priority/tags preenchidos em data/ (bugs, projects, task-refactor-store), 18-frontmatter e 21-combined-stress; 19-meta-bind so status; dailies, meetings e 24-queryjs-advanced so tags
- Colunas: file.name, status, priority, tags
- Valores null: dimmed (cor mais clara) com dash
- Hover: destaque na linha sob o mouse
- Click: abre a nota correspondente
%%

## 2. Filtro Simples (status == active)

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "status == 'active'"
views:
  - type: table
    name: Active Items
    order:
      - file.name
      - priority
      - assignee
      - progress
```

%%
ESPERADO:
- "Active Items (4)": bug-login-timeout, project-kokobrain, 18-frontmatter, 21-combined-stress
- Notas com status planning (project-garden), completed (bug-css-overflow), backlog (task-refactor-store) e todo (19-meta-bind) NAO aparecem
%%

## 3. Filtro com Tag

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "file.hasTag('bug')"
views:
  - type: table
    name: Bugs
    order:
      - file.name
      - priority
      - assignee
      - status
```

%%
ESPERADO:
- "Bugs (2)": apenas notas que tem a tag "bug" no frontmatter
- Deve mostrar bug-login-timeout (active, high, Diego) e bug-css-overflow (completed, medium, Ana)
%%

## 4. Filtro AND Composto

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "status == 'active'"
    - "priority == 'high'"
views:
  - type: table
    name: High Priority Active
    order:
      - file.name
      - assignee
      - progress
      - due
```

%%
ESPERADO:
- Apenas notas que sao AMBOS active E high priority
- "High Priority Active (1)": bug-login-timeout (Diego, 40, 2026-02-20)
- project-kokobrain e active mas priority 1, 18-frontmatter e active mas priority 3
%%

## 5. Filtro OR

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
  or:
    - "file.hasTag('bug')"
    - "file.hasTag('meeting')"
views:
  - type: table
    name: Bugs & Meetings
    order:
      - file.name
      - status
      - tags
```

%%
ESPERADO:
- Notas que tem tag "bug" OU tag "meeting"
- "Bugs & Meetings (5)": bug-login-timeout, bug-css-overflow, meeting-planning-feb10, meeting-standup-feb13, meeting-retro-feb13
%%

## 6. Filtro NOT

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
  not:
    - "file.hasTag('pessoal')"
views:
  - type: table
    name: Work Only
    order:
      - file.name
      - status
      - priority
```

%%
ESPERADO:
- Todas as notas EXCETO as com tag "pessoal"
- "Work Only (38)": so project-garden (tag pessoal) sai
%%

## 7. Filtro com Expressao Numerica

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "progress > 50"
views:
  - type: table
    name: More Than Half Done
    order:
      - file.name
      - progress
      - status
```

%%
ESPERADO:
- Apenas notas com progress > 50
- "More Than Half Done (2)": bug-css-overflow (100) e project-kokobrain (60)
%%

## 8. Sort Simples (A-Z)

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: Alphabetical
    order:
      - file.name
      - status
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- As 39 notas ordenadas alfabeticamente por nome de arquivo: 01-inline-formatting ... 24-queryjs-advanced, depois bug-css-overflow, bug-login-timeout, daily-2026-02-09 ... task-refactor-store
%%

## 9. Sort Multiplo

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: Status + Priority
    order:
      - file.name
      - status
      - priority
    sort:
      - column: status
        direction: ASC
      - column: priority
        direction: DESC
```

%%
ESPERADO:
- Primeiro ordena por status (ASC), depois por priority (DESC) dentro do mesmo status
- Ordem dos status: active (4), backlog, completed, planning, todo; notas sem status (meetings, dailies, testes) ficam no fim
%%

## 10. Limit

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: Top 3
    order:
      - file.name
      - progress
      - status
    sort:
      - column: progress
        direction: DESC
    limit: 3
```

%%
ESPERADO:
- Apenas 3 resultados (os 3 com maior progress)
- bug-css-overflow (100), project-kokobrain (60), bug-login-timeout (40); notas sem progress ficam no fim e nao entram
%%

## 11. Formula (Campo Calculado)

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "progress != null"
formulas:
  remaining: "100 - progress"
views:
  - type: table
    name: Progress Tracker
    order:
      - file.name
      - progress
      - formula.remaining
      - status
properties:
  formula.remaining:
    displayName: Remaining %
```

%%
ESPERADO:
- Coluna "Remaining %" mostra 100 - progress
- "Progress Tracker (5)": bug-login-timeout 40 -> 60, bug-css-overflow 100 -> 0, task-refactor-store 0 -> 100, project-kokobrain 60 -> 40, project-garden 25 -> 75
%%

## 12. Formula Condicional (if)

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
formulas:
  statusLabel: "if(status == 'completed', 'Done', if(status == 'active', 'In Progress', 'Other'))"
views:
  - type: table
    name: Labels
    order:
      - file.name
      - formula.statusLabel
      - priority
properties:
  formula.statusLabel:
    displayName: Status Label
```

%%
ESPERADO:
- Coluna "Status Label" mostra texto condicional:
  - completed -> "Done"
  - active -> "In Progress"
  - qualquer outro -> "Other"
- 39 linhas: 1 "Done" (bug-css-overflow), 4 "In Progress" (bug-login-timeout, project-kokobrain, 18-frontmatter, 21-combined-stress), 34 "Other"
%%

## 13. Display Names (Colunas Renomeadas)

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: Custom Names
    order:
      - file.name
      - assignee
      - progress
      - due
properties:
  file.name:
    displayName: Note
  assignee:
    displayName: Owner
  progress:
    displayName: "Progress (%)"
  due:
    displayName: Deadline
```

%%
ESPERADO:
- Headers da tabela usam os nomes customizados:
  - file.name -> "Note"
  - assignee -> "Owner"
  - progress -> "Progress (%)"
  - due -> "Deadline"
- 39 linhas; Owner/Progress/Deadline preenchidos so nas 5 notas de data/ com essas propriedades (bugs, task, projects)
%%

## 14. View Filter (Filtro global + filtro da view)

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "status != 'backlog'"
views:
  - type: table
    name: Active Non-Bugs
    filters: "!file.hasTag('bug')"
    order:
      - file.name
      - status
      - priority
```

%%
ESPERADO:
- Filtro global remove backlog
- Filtro da view TAMBEM remove bugs
- Resultado: notas que NAO sao backlog E NAO sao bugs
- "Active Non-Bugs (36)": as 39 notas menos task-refactor-store (backlog) e os 2 bugs; notas sem status passam (null != 'backlog')
%%

## 15. Metadados de Arquivo

```collection
filters: 'file.folder.contains("/markdown-editor-vault")'
views:
  - type: table
    name: File Info
    order:
      - file.name
      - file.folder
      - file.ext
      - file.size
```

%%
ESPERADO:
- Colunas mostram metadados do arquivo (path, folder, extension, size)
- 39 linhas; as 15 notas de data/ mostram a pasta .../markdown-editor-vault/data
%%

## 16. Bloco Collection Vazio (Edge Case)

```collection
```

%%
ESPERADO:
- Deve mostrar erro "YAML must be an object"
- NAO deve crashar o editor
%%

## 17. YAML Invalido (Edge Case)

```collection
views: not-an-array
```

%%
ESPERADO:
- Deve mostrar erro "Field 'views' must be an array"
- NAO deve crashar o editor
%%

## 18. Views Vazio (Edge Case)

```collection
views: []
```

%%
ESPERADO:
- Deve mostrar erro "Field 'views' must not be empty"
%%

## 19. View sem Type (Edge Case)

```collection
views:
  - name: Missing Type
    order:
      - file.name
```

%%
ESPERADO:
- Deve mostrar erro "View at index 0 is missing 'type'"
%%

## 20. Filtro Sem Resultados

```collection
filters:
  and:
    - 'file.folder.contains("/markdown-editor-vault")'
    - "file.hasTag('tag-que-nao-existe')"
views:
  - type: table
    name: Empty
    order:
      - file.name
```

%%
ESPERADO:
- Header mostra "Empty (0)"
- Mensagem "No results match the current filters"
%%

```

---

## `21-combined-stress.md`

```markdown
---
title: Teste de Stress Combinado
tags:
  - stress-test
  - combined
status: active
---

# Teste: Combinacoes Complexas e Stress Test

%%
COMO TESTAR:
- Este arquivo combina multiplos features em contextos complexos
- Verifique que cada feature funciona corretamente mesmo quando combinado com outros
- Verifique performance (sem lag ao mover cursor)
- Verifique que nao ha conflitos entre plugins
%%

## 1. Formatacao Inline Combinada em Texto Denso

Este paragrafo tem **negrito**, *italico*, ***negrito-italico***, ~~tachado~~, `codigo`, ==highlight==, [link](https://example.com), [[wikilink]], e nota^[inline footnote] tudo na mesma frase. Mais texto aqui com $E=mc^2$ formula inline e outra [[nota|com display text]] e finalmente um block ref. ^stress-001

%%
ESPERADO:
- CADA feature deve funcionar independentemente
- Mover cursor sobre qualquer elemento revela apenas os marcadores DAQUELE elemento
- Performance deve ser aceitavel (sem lag perceptivel)
%%

## 2. Lista com Formatacao Rica

- **Item negrito** com *italico* e `codigo`
- Item com [link externo](https://example.com) e [[wikilink interno]]
- Item com ==highlight== e ~~tachado~~
- Item com formula $x^2 + y^2 = z^2$
- [x] Task completa com **negrito**
- [ ] Task pendente com [[link para nota]]
  - Sub-item com `codigo` e *italico*
    - Sub-sub com ==highlight==
      1. Ordenada nivel 4 com **negrito**

%%
ESPERADO:
- Todos os niveis de aninhamento devem funcionar
- Formatacao inline em cada nivel deve ser independente
- Checkboxes devem ser interativos mesmo com formatacao
%%

## 3. Blockquote com Callout e Formatacao

> Blockquote normal com **negrito** e [link](https://example.com).

> [!tip] Dica com Formatacao
> Este callout tem **negrito**, *italico* e `codigo`.
> E tambem tem [[wikilinks]] e ==highlight==.
> - Lista dentro do callout
> - [x] Task dentro do callout
> - Outro item com $formula$

> [!warning]- Callout Dobravel com Conteudo Rico
> Este callout comeca colapsado.
> Tem **formatacao** completa.
>
> > Blockquote dentro de callout (aninhamento duplo).

%%
ESPERADO:
- Blockquote e callout devem ser distinguidos corretamente
- Formatacao inline funciona dentro de ambos
- Lista e task dentro de callout devem funcionar
- Callout dobravel deve expandir/colapsar com todo conteudo
%%

## 4. Tabela com Conteudo Complexo

| Feature | Exemplo | Status |
|---------|---------|--------|
| **Negrito** | Texto **bold** | `INPUT[inlineSelect(ok, falha):status]` |
| *Italico* | Texto *italic* | Testado |
| `Codigo` | `inline code` | ~~Removido~~ |
| [Link](https://example.com) | [[Wikilink]] | ==Highlight== |
| $Math$ | $x^2$ | Nota[^tab] |

[^tab]: Nota de rodape referenciada na tabela.

%%
ESPERADO:
- Toda formatacao inline dentro de celulas
- Meta-bind select funcional dentro da tabela
- Footnote referenciada na tabela deve funcionar
%%

## 5. Heading com Todos os Tipos de Formatacao

## Heading com **negrito** e *italico* e `codigo` e ~~tachado~~

### Heading com [link](https://example.com) e [[wikilink]]

#### Heading com ==highlight== e $formula$

%%
ESPERADO:
- Headings devem suportar toda formatacao inline
- Marcadores # devem ser independentes dos marcadores inline
%%

## 6. Codigo Dentro de Contextos Variados

Inline: `const x = 42;`

> Dentro de blockquote: `const y = 100;`

- Dentro de lista: `const z = 200;`

> [!note] Dentro de Callout
> Codigo: `const w = 300;`

%%
ESPERADO:
- Codigo inline deve ter mesmo estilo visual em todos os contextos
- Background + monospace + border-radius consistente
%%

## 7. Links em Todos os Contextos

Paragrafo: [link](https://example.com) e [[wikilink]] e https://bare-url.com

> Blockquote: [link](https://example.com) e [[wikilink]]

- Lista: [link](https://example.com) e [[wikilink]]

> [!tip] Callout com [link](https://example.com) e [[wikilink]]
> Conteudo do callout.

| Contexto | Link |
|----------|------|
| Tabela | [link](https://example.com) |

%%
ESPERADO:
- Links devem funcionar em todos os contextos
- Cmd+Click deve abrir em todos os contextos
%%

## 8. Multiplos Blocos em Sequencia

```js
const a = 1;
```

```python
b = 2
```

```rust
let c = 3;
```

---

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

---

```mermaid
graph LR
    A --> B --> C
```

%%
ESPERADO:
- Blocos consecutivos devem ser independentes
- Linhas horizontais entre blocos devem funcionar
- Cada bloco com seu proprio widget
%%

## 9. Comentarios em Contextos Variados

Texto %%comentario oculto%% visivel.

- Lista com %%comentario%% item

> Blockquote com %%comentario%% texto

%%
Este bloco de comentario esta entre
dois elementos de teste.
%%

Mais texto apos bloco de comentario.

%%
ESPERADO:
- Comentarios ocultos em todos os contextos
- Fluxo de texto nao afetado pelos comentarios ocultos
%%

## 10. Stress Test de Performance

**a** *b* **c** *d* **e** *f* **g** *h* **i** *j*
`1` `2` `3` `4` `5` `6` `7` `8` `9` `10`
==x== ==y== ==z== ==w== ==v== ==u== ==t== ==s== ==r== ==q==
~~a~~ ~~b~~ ~~c~~ ~~d~~ ~~e~~ ~~f~~ ~~g~~ ~~h~~ ~~i~~ ~~j~~
[a](https://a.com) [b](https://b.com) [c](https://c.com) [d](https://d.com)
[[nota1]] [[nota2]] [[nota3]] [[nota4]] [[nota5]]
$a$ $b$ $c$ $d$ $e$ $f$ $g$ $h$ $i$ $j$

%%
ESPERADO:
- Muitos elementos inline na mesma pagina
- Performance deve ser aceitavel: sem lag ao scrollar ou mover cursor
- Cada elemento ainda deve funcionar individualmente
%%

## 11. Embeds Multiplos

![[nota-para-embed]]

![[outra-nota-embed#Secao]]

![[imagem-teste.png|400]]

%%
ESPERADO:
- Multiplos embeds na mesma pagina
- Cada embed carrega independentemente
- Loading states individuais
%%

## 12. Documento Longo com Scroll

%%
ESPERADO ao scrollar:
- visibleRanges deve limitar decoracoes ao viewport
- Performance constante independente do tamanho do documento
- Decoracoes reconstruidas ao scrollar para novas areas
%%

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia.

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia.

---

Fim do teste de stress. Se voce chegou ate aqui sem bugs, o editor esta solido!

```

---

## `22-queryjs.md`

```markdown
# Test: QueryJS

%%
COMO TESTAR:
- Every block reads only notes in this folder and its subfolders (`` kb.pages(`"${kb.current().file.folder}"`) ``), so it lists the same notes whether this folder is its own vault or nested in a large one
- Sections with tags or frontmatter (`#projeto`, `#type/project`, status) read the fake data notes in `data/` plus the test notes of this folder that carry tags, tasks or status (02, 03, 18, 19, 21, 24)
- The counts below assume this folder holds only its own files: 39 notes (24 test notes + 15 in `data/`)
- Cada bloco ```queryjs deve renderizar resultado inline quando cursor esta fora
- Cursor DENTRO do bloco: mostra JavaScript raw
- Cursor FORA do bloco: mostra output renderizado
- Erros de script devem aparecer inline (nunca crashar o editor)
%%

## 1. Lista Simples de Todas as Notas

```queryjs
kb.list(kb.pages(`"${kb.current().file.folder}"`).file.link)
```

%%
ESPERADO:
- Lista <ul> com 39 links clicaveis: as 24 notas de teste e as 15 notas de data/
- Links em cor de wikilink, com underline
- Click no link abre a nota no editor
- Proxy property access: .file.link mapeia automaticamente
%%

## 2. Lista com Limite

```queryjs
kb.list(kb.pages(`"${kb.current().file.folder}"`).limit(3).file.link)
```

%%
ESPERADO:
- Apenas 3 links aparecem: 01-inline-formatting, 02-headings, 03-lists (o indice e ordenado por caminho)
- Verifica que .limit() funciona no DataArray
%%

## 3. Filtro por Tag

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`).whereTag('projeto')
kb.header(3, `Projetos (${pages.length})`)
kb.list(pages.file.link)
```

%%
ESPERADO:
- Header h3 com contagem de notas com tag `#projeto`
- Lista de links apenas das notas que tem tag "projeto" (frontmatter ou inline)
- "Projetos (2)": project-kokobrain e project-garden
%%

## 4. Filtro por Pasta

```queryjs
kb.list(kb.pages(`"${kb.current().file.folder}/data"`).file.link)
```

%%
ESPERADO:
- Apenas as 15 notas da subpasta data/ desta pasta (bugs, task, projects, meetings, dailies)
- Nenhuma nota de teste (01-24) aparece
%%

## 5. Pagina Atual (kb.current)

```queryjs
const current = kb.current()
if (current) {
    kb.paragraph(`Arquivo: ${current.file.basename}`)
    kb.paragraph(`Pasta: ${current.file.folder}`)
    kb.paragraph(`Tamanho: ${current.file.size} bytes`)
} else {
    kb.paragraph("Nao foi possivel encontrar a pagina atual")
}
```

%%
ESPERADO:
- Mostra basename do arquivo atual (ex: "22-queryjs")
- Mostra pasta do arquivo
- Mostra tamanho em bytes
%%

## 6. Tabela com Headers e Rows

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`).limit(5)
kb.table(
    ["Nome", "Pasta", "Tags"],
    pages.map(p => [
        p.file.link,
        p.file.folder,
        p.file.tags.join(", ")
    ])
)
```

%%
ESPERADO:
- Tabela com 3 colunas: Nome, Pasta, Tags
- Coluna "Nome" mostra links clicaveis (DVLink renderizado como <a>)
- Coluna "Tags" vazia em 4 linhas; 02-headings mostra "Sem" (a linha `#Sem espaco` vira tag inline)
- Exatamente 5 linhas (01..05, as primeiras das 39 notas na ordem do indice, que e ordenado por caminho)
%%

## 7. Propriedades do Frontmatter

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status !== undefined)
kb.table(
    ["Nota", "Status", "Priority"],
    pages.map(p => [p.file.link, p.status, p.priority ?? "—"])
)
```

%%
ESPERADO:
- Apenas notas que tem propriedade "status" no frontmatter: 8 linhas
  - bug-login-timeout: active / high
  - bug-css-overflow: completed / medium
  - task-refactor-store: backlog / low
  - project-kokobrain: active / 1
  - project-garden: planning / 3
  - 18-frontmatter: active / 3
  - 19-meta-bind: todo / "—" (usa `prioridade`, nao `priority`)
  - 21-combined-stress: active / "—"
%%

## 8. DataArray Chaining (where + sort + limit)

```queryjs
const result = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.file.tags.length > 0)
    .sort(p => p.file.basename)
    .limit(5)

kb.header(3, `Notas com tags (top 5 por nome)`)
kb.list(result.map(p => `${p.file.basename} — ${p.file.tags.join(", ")}`))
```

%%
ESPERADO:
- Filtra notas que tem pelo menos 1 tag
- Ordena por basename alfabeticamente
- Pega apenas as 5 primeiras
- Mostra como lista: "nome — tag1, tag2"
- 02-headings — Sem; 18-frontmatter — teste, manual, markdown; 21-combined-stress — stress-test, combined; 24-queryjs-advanced — area/dev, team/engineering; bug-css-overflow — bug, frontend
%%

## 9. Datas (DVDateTime)

```queryjs
const hoje = kb.date()
const ontem = hoje.minus({ days: 1 })
const semana = hoje.startOf('week')

kb.paragraph(`Hoje: ${hoje.toISODate()}`)
kb.paragraph(`Ontem: ${ontem.toISODate()}`)
kb.paragraph(`Inicio da semana (segunda): ${semana.toISODate()}`)
kb.paragraph(`Ano: ${hoje.year}, Mes: ${hoje.month}, Dia: ${hoje.day}`)
```

%%
ESPERADO:
- Mostra data de hoje no formato YYYY-MM-DD
- Ontem = hoje - 1 dia
- Inicio da semana = segunda-feira mais recente
- Ano, mes (1-12), dia corretos
%%

## 10. kb.el() — Elemento Customizado

```queryjs
kb.el('div', 'Conteudo customizado', {
    attr: { style: 'padding: 12px; background: rgba(100,100,255,0.1); border-radius: 8px; border: 1px solid rgba(100,100,255,0.3);' },
    cls: 'my-custom-class'
})
```

%%
ESPERADO:
- Div com fundo azulado semi-transparente
- Bordas arredondadas
- Texto "Conteudo customizado"
%%

## 11. Task List

```queryjs
kb.taskList([
    { text: "Implementar QueryJS parser", completed: true },
    { text: "Implementar QueryJS widget", completed: true },
    { text: "Implementar QueryJS API", completed: true },
    { text: "Testar manualmente", completed: false },
    { text: "Testar com scripts reais", completed: false },
])
```

%%
ESPERADO:
- Lista com checkboxes
- 3 primeiros marcados como done (checked)
- 2 ultimos nao marcados
- Checkboxes sao desabilitados (readonly)
%%

## 11b. Tasks de Paginas (file.tasks)

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.file.tasks.length > 0)

kb.header(3, `Notas com tasks (${pages.length})`)
for (const p of pages) {
    kb.header(4, p.file.link)
    kb.taskList(p.file.tasks)
}
```

%%
ESPERADO:
- "Notas com tasks (4)": 03-lists (12 tasks), 21-combined-stress (2), project-kokobrain (6), project-garden (4)
- Para cada nota: header h4 com link + lista de tasks com checkboxes
- Tasks dentro de callouts (05-callouts, 21-combined-stress) nao contam
- Tasks checked aparecem marcadas, unchecked aparecem desmarcadas
- Notas sem tasks NAO aparecem
%%

## 11c. Tasks Pendentes desta Pasta

```queryjs
const allTasks = kb.pages(`"${kb.current().file.folder}"`).file.tasks
    .where(t => !t.completed)

kb.header(3, `Pendentes (${allTasks.length})`)
kb.taskList(allTasks)
```

%%
ESPERADO:
- Lista flat de TODAS as tasks nao completadas desta pasta
- "Pendentes (10)": 3 de 03-lists, 1 de 21-combined-stress, 3 de project-kokobrain, 3 de project-garden
- Status estendidos ([/], [-], [?], [>], [!]) contam como completos
- Nenhuma task marcada como completed deve aparecer
%%

## 11d. Tasks por Projeto

```queryjs
const projetos = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/project')
    .where(p => p.file.tasks.length > 0)

for (const p of projetos) {
    const total = p.file.tasks.length
    const done = p.file.tasks.filter(t => t.completed).length
    kb.header(4, `${p.file.basename} (${done}/${total})`)
    kb.taskList(p.file.tasks)
}
```

%%
ESPERADO:
- Apenas notas com tag `#type/project` que possuem tasks
- Cada projeto mostra header com nome e contagem done/total: "project-garden (1/4)" e depois "project-kokobrain (3/6)" (ordem do indice)
- Tasks renderizadas com checkboxes corretos
%%

## 11e. Resumo de Tasks em Tabela

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.file.tasks.length > 0)
    .sort(p => p.file.tasks.filter(t => !t.completed).length, 'desc')

kb.table(
    ["Nota", "Total", "Feitas", "Pendentes"],
    pages.map(p => {
        const total = p.file.tasks.length
        const done = p.file.tasks.filter(t => t.completed).length
        return [p.file.link, total, done, total - done]
    })
)
```

%%
ESPERADO:
- Tabela com 4 colunas: Nota (link), Total, Feitas, Pendentes
- Ordenada por pendentes decrescente (notas com mais pendentes primeiro)
- Apenas notas que tem tasks: 4 linhas
  - 03-lists 12/9/3, project-garden 4/1/3, project-kokobrain 6/3/3 (empatadas, ordem do indice)
  - 21-combined-stress 2/1/1 por ultimo
%%

## 12. Paragrafos e Headers

```queryjs
kb.header(1, "Titulo Principal")
kb.header(2, "Subtitulo")
kb.paragraph("Este e um paragrafo normal com texto.")
kb.span("E este e um span inline.")
```

%%
ESPERADO:
- h1 grande e bold
- h2 medio e bold
- Paragrafo como <p>
- Span como <span> (inline, mesma linha)
%%

## 13. fileLink e compare

```queryjs
const link1 = kb.fileLink("/vault/test.md", false, "Nota de Teste")
const link2 = kb.fileLink("/vault/other.md")

kb.list([link1, link2])
kb.paragraph(`compare(1, 2) = ${kb.compare(1, 2)}`)
kb.paragraph(`compare(2, 2) = ${kb.compare(2, 2)}`)
kb.paragraph(`equal(1, 1) = ${kb.equal(1, 1)}`)
kb.paragraph(`isArray([1,2]) = ${kb.isArray([1,2])}`)
```

%%
ESPERADO:
- Lista com 2 links: "Nota de Teste" e "other"
- compare(1,2) = -1 (ou negativo)
- compare(2,2) = 0
- equal(1,1) = true
- isArray([1,2]) = true
%%

## 14. Erro no Script (Tratamento Gracioso)

```queryjs
isso_nao_existe.metodo_inexistente()
```

%%
ESPERADO:
- Mensagem de erro inline: "QueryJS Error: isso_nao_existe is not defined"
- Texto vermelho/italic
- Editor NAO crasha — o resto da pagina continua normal
%%

## 15. Erro de Sintaxe

```queryjs
const x = {{{
```

%%
ESPERADO:
- Mensagem de erro de sintaxe inline
- Editor continua funcionando normalmente
%%

## 16. GroupBy

```queryjs
const grouped = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status !== undefined)
    .groupBy(p => p.status)

for (const group of grouped) {
    kb.header(4, `Status: ${group.key} (${group.rows.length})`)
    kb.list(group.rows.file.link)
}
```

%%
ESPERADO:
- Notas agrupadas por status (ordem da primeira ocorrencia)
- Cada grupo tem header h4 com nome do status e contagem
- "Status: active (4)", "Status: todo (1)", "Status: completed (1)", "Status: planning (1)", "Status: backlog (1)"
- Lista de links dentro de cada grupo
- Proxy .file.link funciona em group.rows (que e DataArray)
%%

## 17. Bloco Vazio

```queryjs
```

%%
ESPERADO:
- Bloco renderizado vazio (sem erro, sem conteudo)
- Widget aparece como container vazio
%%

## 18. Async/Await

```queryjs
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms))
await delay(100)
kb.paragraph("Carregou apos 100ms de delay!")
```

%%
ESPERADO:
- Apos 100ms, mostra "Carregou apos 100ms de delay!"
- O await e detectado e o script e wrappado em async IIFE automaticamente
%%

## 19. Acesso ao DOM (Sem Sandbox)

```queryjs
const div = kb.el('div', '', { attr: { style: 'padding: 8px;' } })
const canvas = document.createElement('canvas')
canvas.width = 200
canvas.height = 50
canvas.style.border = '1px solid rgba(150,150,150,0.3)'
canvas.style.borderRadius = '4px'
div.appendChild(canvas)

const ctx = canvas.getContext('2d')
if (ctx) {
    ctx.fillStyle = '#7c3aed'
    for (let i = 0; i < 10; i++) {
        const h = Math.random() * 40 + 5
        ctx.fillRect(i * 20 + 2, 50 - h, 16, h)
    }
}
kb.paragraph("Canvas renderizado acima com barras aleatorias")
```

%%
ESPERADO:
- Canvas com 10 barras roxas de altura aleatoria
- Demonstra que document.createElement funciona (sem sandbox)
- Texto abaixo confirmando
%%

## 20. Proxy Deep Access Complexo

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
const basenames = pages.file.basename
const tags = pages.file.tags

kb.paragraph(`Total de paginas: ${pages.length}`)
kb.paragraph(`Basenames: ${basenames.join(", ")}`)
kb.paragraph(`Todas as tags (flat): ${tags.distinct().join(", ")}`)
```

%%
ESPERADO:
- pages.file.basename → DataArray<string> via Proxy
- pages.file.tags → DataArray (flattenado, tags de todas as notas)
- .distinct() remove duplicatas
- .join() serializa como string separada por virgula
- "Total de paginas: 39"; 19 tags distintas, na ordem da primeira ocorrencia no indice: "Sem, teste, manual, markdown, stress-test, combined, area/dev, team/engineering, bug, ..."
%%

## 21. Inlinks e Outlinks

```queryjs
const current = kb.current()
if (current) {
    kb.header(3, "Inlinks")
    if (current.file.inlinks.length > 0) {
        kb.list(current.file.inlinks)
    } else {
        kb.paragraph("Nenhuma nota aponta para este arquivo")
    }

    kb.header(3, "Outlinks")
    if (current.file.outlinks.length > 0) {
        kb.list(current.file.outlinks)
    } else {
        kb.paragraph("Este arquivo nao possui links para outras notas")
    }
}
```

%%
ESPERADO:
- Mostra inlinks (notas que linkam para esta) como lista de links clicaveis
- Mostra outlinks (notas que esta linka) como lista de links clicaveis
- Se nenhum, mostra mensagem informativa
- Inlinks: project-kokobrain (a nota em data/ tem um wikilink para esta)
- Outlinks: "Este arquivo nao possui links para outras notas"
%%

```

---

## `23-queryjs-real-scripts.md`

```markdown
# Test: QueryJS — Scripts Reais

%%
COMO TESTAR:
- Every block reads only notes in this folder and its subfolders (`` kb.pages(`"${kb.current().file.folder}"`) ``), so it lists the same notes whether this folder is its own vault or nested in a large one
- The data comes from the fake notes in `data/`: 7 daily notes (2026-02-09..15), 3 meetings, 2 projects, 2 bugs, 1 backlog task
- The counts below assume this folder holds only its own files: 39 notes (24 test notes + 15 in `data/`)
- Sections 3 and 5 load their kb.view() script from `__system/queryjs/` at the vault root: a script path cannot be relative to the note (see help/examples/SCOPING.md), so copy that folder to the vault root for them
- Abra ESTE arquivo no vault
- Os blocos queryjs devem renderizar resultados inline
%%

---

## 1. Meeting List (inline) — Visao do daily-2026-02-13

%%
Este bloco simula o meeting-list.js rodando dentro da nota daily-2026-02-13.
Para testar de verdade, abra o daily-2026-02-13.md que contem [[meeting-standup-feb13]]
e [[meeting-retro-feb13]], e adicione o bloco queryjs la.

Aqui testamos o script inline para validar que a API funciona:
%%

```queryjs
// Versao simplificada do meeting-list usando whereTag()
const meetings = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/meeting')

kb.header(3, `Todas as reunioes (${meetings.length})`)
kb.list(meetings.file.link)
```

%%
ESPERADO:
- Header h3 "Todas as reunioes (3)"
- Lista com links clicaveis para meeting-standup-feb13, meeting-retro-feb13, meeting-planning-feb10 (todas em data/)
%%

## 2. Meeting List Completo (inline) — Filtro por data

```queryjs
const targetDate = kb.date("2026-02-13");

const resultado = kb.pages(`"${kb.current().file.folder}"`)
    .whereTag('type/meeting')
    .whereDate('created', targetDate, targetDate);

kb.header(3, `Reunioes de 13/02 (${resultado.length})`)
kb.list(resultado.file.link);
```

%%
ESPERADO:
- Header "Reunioes de 13/02 (2)"
- Apenas meeting-standup-feb13 e meeting-retro-feb13 (criados em 2026-02-13)
- meeting-planning-feb10 NAO aparece (criado em 2026-02-10)
%%

## 3. Meeting List via kb.view()

%%
Este teste carrega o script meeting-list.js do vault via kb.view().
So funciona se __system/queryjs/meeting-list.js existir no vault.
Como este arquivo nao tem inlinks para meetings, o resultado sera vazio.
Para testar de verdade, abra o daily-2026-02-13.md.
%%

```queryjs
try {
    await kb.view("__system/queryjs/meeting-list")
} catch (e) {
    kb.paragraph(`Erro ao carregar script: ${e.message}`)
    kb.paragraph("Certifique-se de que __system/queryjs/meeting-list.js esta no vault")
}
```

%%
ESPERADO (neste arquivo):
- Lista vazia (pois este arquivo nao tem inlinks para meetings)
- OU erro se o arquivo .js nao existe no vault

ESPERADO (no daily-2026-02-13.md):
- Lista com 2 meetings: standup e retro
%%

## 4. Weekly Tracking — Tabela de Metricas

```queryjs
const weekStart = kb.date("2026-02-09");
const weekEnd = weekStart.plus({ days: 6 });

const fields = [
  { key: 'life_track_sleep_quality', label: 'Sleep' },
  { key: 'life_track_energy', label: 'Energy' },
  { key: 'life_track_mood', label: 'Mood' },
  { key: 'life_track_health_water', label: 'Water' },
  { key: 'life_track_health_meditation', label: 'Meditation' },
  { key: 'life_track_health_exercices', label: 'Exercise' },
];

// getDaysInRange replaces manual loop
const diasSemana = kb.getDaysInRange(weekStart, weekEnd);

const allDaily = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily');

kb.paragraph(`Encontrados ${allDaily.length} daily notes com tag type/journal/daily`)

// whereDate replaces manual date filtering
const dailyNotes = allDaily
  .whereDate('created', weekStart, weekEnd)
  .sort(p => kb.tryDate(p.created)?.ts ?? 0);

kb.paragraph(`${dailyNotes.length} notas encontradas na semana de ${weekStart.toISODate()}`)

// Tabela com dados brutos
const nomeDias = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
kb.table(
  ["Dia", ...fields.map(f => f.label)],
  dailyNotes.map((p, i) => {
    const dt = kb.tryDate(p.created);
    const dayIdx = dt ? diasSemana.findIndex(d => d.hasSame(dt, 'day')) : i;
    return [
      `${nomeDias[dayIdx >= 0 ? dayIdx : i]} ${dt ? dt.toISODate() : '?'}`,
      ...fields.map(f => kb.number(p[f.key]))
    ];
  })
);
```

%%
ESPERADO:
- Texto "Encontrados 7 daily notes com tag type/journal/daily"
- Texto "7 notas encontradas na semana de 2026-02-09"
- Tabela com 7 linhas (Mon-Sun) e 7 colunas (Dia + 6 metricas)
- Valores variam de 0 a 5
- Wednesday (11/02) tem valores mais baixos (2, 2, 3, 3, 0, 0)
- Thursday (12/02) tem valores mais altos (5, 5, 5, 5, 4, 5)
%%

## 5. Weekly Tracking Chart via kb.view()

%%
Este teste carrega o script completo com Chart.js.
Requer conexao com internet para carregar Chart.js do CDN.
%%

```queryjs
try {
    await kb.view("__system/queryjs/weekly-wellness-chart")
} catch (e) {
    kb.paragraph(`Erro ao carregar script: ${e.message}`)
    kb.paragraph("Certifique-se de que __system/queryjs/weekly-wellness-chart.js esta no vault")
}
```

%%
ESPERADO:
- Se carregado de dentro do weekly-2026-W07.md (fica em help/examples/queryjs-features/, nao nesta pasta; tem created: 2026-02-09):
  - Radar chart com 7 datasets (um por dia)
  - Cores diferentes para cada dia (azul, verde, laranja, roxo, rosa, teal, amarelo)
  - Tabela "Weekly Averages" com barras visuais (blocos unicode)
- Se carregado de ESTE arquivo (sem frontmatter created):
  - Erro ou "Nenhum diario preenchido esta semana"
%%

## 6. DVDateTime — Operacoes de Data

```queryjs
const hoje = kb.date("2026-02-13")

kb.header(3, "Operacoes com DVDateTime")

kb.paragraph(`Data: ${hoje.toISODate()}`)
kb.paragraph(`Ano: ${hoje.year}, Mes: ${hoje.month}, Dia: ${hoje.day}`)
kb.paragraph(`Timestamp: ${hoje.ts}`)

const amanha = hoje.plus({ days: 1 })
kb.paragraph(`Amanha: ${amanha.toISODate()}`)

const semanaPassada = hoje.minus({ days: 7 })
kb.paragraph(`Semana passada: ${semanaPassada.toISODate()}`)

const inicioSemana = hoje.startOf('week')
kb.paragraph(`Inicio da semana (segunda): ${inicioSemana.toISODate()}`)

const inicioMes = hoje.startOf('month')
kb.paragraph(`Inicio do mes: ${inicioMes.toISODate()}`)

// Comparacao
const d1 = kb.date("2026-02-13")
const d2 = kb.date("2026-02-13")
const d3 = kb.date("2026-02-14")
kb.paragraph(`Mesmo dia (13 vs 13): ${d1.hasSame(d2, 'day')}`)
kb.paragraph(`Mesmo dia (13 vs 14): ${d1.hasSame(d3, 'day')}`)
kb.paragraph(`d1 < d3: ${d1 < d3}`)
```

%%
ESPERADO:
- Data: 2026-02-13
- Ano: 2026, Mes: 2, Dia: 13
- Timestamp: numero em ms
- Amanha: 2026-02-14
- Semana passada: 2026-02-06
- Inicio da semana: 2026-02-09 (segunda-feira)
- Inicio do mes: 2026-02-01
- Mesmo dia (13 vs 13): true
- Mesmo dia (13 vs 14): false
- d1 < d3: true
%%

## 7. DataArray — Proxy e Chaining

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)

kb.header(3, "DataArray Proxy e Chaining")
kb.paragraph(`Total de paginas: ${pages.length}`)

// Proxy deep access
const basenames = pages.file.basename
kb.paragraph(`Basenames: ${basenames.join(", ")}`)

// Tags (flatten via to())
const allTags = pages.file.tags.distinct()
kb.paragraph(`Tags unicas: ${allTags.join(", ")}`)

// Chaining complexo
const projectPages = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/project')
    .sort(p => p.priority)
    .limit(5)

kb.header(4, `Projetos por prioridade (${projectPages.length})`)
kb.table(
    ["Projeto", "Status", "Prioridade"],
    projectPages.map(p => [p.file.link, p.status, p.priority])
)
```

%%
ESPERADO:
- Total de paginas: 39 (24 notas de teste + 15 em data/)
- Basenames: lista separada por virgula com os 39 nomes
- Tags unicas: as 19 tags desta pasta, sem duplicatas
- Tabela de projetos ordenada por prioridade
  - project-kokobrain (priority: 1, status: active)
  - project-garden (priority: 3, status: planning)
%%

## 8. Projetos Ativos — Filtro por Frontmatter

```queryjs
const ativos = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status === "active")

kb.header(3, `Projetos Ativos (${ativos.length})`)

for (const p of ativos) {
    const el = kb.el('div', '', {
        attr: {
            style: 'padding: 8px 12px; margin: 4px 0; border-radius: 6px; border: 1px solid rgba(100,200,100,0.3); background: rgba(100,200,100,0.05);'
        }
    })
    const title = document.createElement('strong')
    title.textContent = p.file.basename
    el.appendChild(title)

    if (p.priority) {
        const badge = document.createElement('span')
        badge.textContent = ` P${p.priority}`
        badge.style.cssText = 'margin-left: 8px; padding: 1px 6px; border-radius: 10px; font-size: 11px; background: rgba(100,200,100,0.2);'
        el.appendChild(badge)
    }
}
```

%%
ESPERADO:
- Header "Projetos Ativos (4)": o filtro e so status: active, entao alem de project-kokobrain entram bug-login-timeout, 18-frontmatter e 21-combined-stress
- Cards estilizados com borda verde; badges: project-kokobrain "P1", bug-login-timeout "Phigh", 18-frontmatter "P3", 21-combined-stress sem badge
- Demonstra kb.el() + DOM manipulation direta
%%

## 9. GroupBy — Notas Agrupadas por Tag

```queryjs
const meetings = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/meeting')
const grouped = meetings.groupBy(p => {
    const teamTag = p.file.tags.find(t => t.startsWith('team/'))
    return teamTag ? teamTag.replace('team/', '') : 'sem-time'
})

for (const group of grouped) {
    kb.header(4, `Time: ${group.key} (${group.rows.length})`)
    kb.list(group.rows.file.link)
}
```

%%
ESPERADO:
- "Time: product (1)" com planning (primeiro na ordem do indice)
- "Time: engineering (2)" com retro e standup
- Proxy .file.link funciona dentro de group.rows (DataArray)
%%

## 10. Inlinks e Outlinks

```queryjs
// Busca o daily de 13/02 que tem links para meetings
const daily13 = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.file.basename === "daily-2026-02-13")
    .first()

if (daily13) {
    kb.header(3, `Links de ${daily13.file.basename}`)

    kb.header(4, `Outlinks (${daily13.file.outlinks.length})`)
    if (daily13.file.outlinks.length > 0) {
        kb.list(daily13.file.outlinks)
    } else {
        kb.paragraph("Nenhum outlink encontrado")
    }

    kb.header(4, `Inlinks (${daily13.file.inlinks.length})`)
    if (daily13.file.inlinks.length > 0) {
        kb.list(daily13.file.inlinks)
    } else {
        kb.paragraph("Nenhum inlink encontrado")
    }
} else {
    kb.paragraph("daily-2026-02-13 nao encontrado nesta pasta")
}
```

%%
ESPERADO:
- Outlinks (2) de daily-2026-02-13: meeting-standup-feb13, meeting-retro-feb13
- Inlinks (2): as mesmas duas reunioes, que linkam de volta para o daily
- Os outlinks dependem do backlinksStore ter indexado os [[wikilinks]] no conteudo
%%

```

---

## `24-queryjs-advanced.md`

```markdown
---
tags:
  - area/dev
  - team/engineering
---

# Test: QueryJS — Advanced Use Cases

%%
COMO TESTAR:
- Every block reads only notes in this folder and its subfolders (`` kb.pages(`"${kb.current().file.folder}"`) ``), so it lists the same notes whether this folder is its own vault or nested in a large one
- The data comes from the fake notes in `data/` (7 dailies 2026-02-09..15, 3 meetings, 2 projects, 2 bugs, 1 backlog task) plus the test notes of this folder that carry tags or status (02, 18, 19, 21 and this note)
- The counts below assume this folder holds only its own files: 39 notes (24 test notes + 15 in `data/`)
- This note's tags (area/dev, team/engineering) exist only so section 9 finds related notes
- Abra ESTE arquivo no vault
- Os blocos queryjs devem renderizar resultados inline
%%

---

## 1. Dashboard — Resumo desta Pasta (kb.ui.cards)

```queryjs
const all = kb.pages(`"${kb.current().file.folder}"`)
const withTags = all.where(p => p.file.tags.length > 0)
const withStatus = all.where(p => p.status !== undefined)

kb.ui.cards([
    { label: 'Total Notes', value: all.length, color: 'blue', icon: '📝' },
    { label: 'With Tags', value: withTags.length, color: 'green', icon: '🏷️' },
    { label: 'With Status', value: withStatus.length, color: 'orange', icon: '📊' },
], { columns: 3 })
```

%%
ESPERADO:
- Grid com 3 cards lado a lado
- Card 1: Total Notes 39 (numero grande + label + icon)
- Card 2: With Tags 19 (15 de data/ + 02-headings, 18-frontmatter, 21-combined-stress, esta nota)
- Card 3: With Status 8 (5 de data/ + 18-frontmatter, 19-meta-bind, 21-combined-stress)
- Cores: azul, verde, laranja (semi-transparentes)
- Resultado identico ao Test 1 antigo, mas com ~5 linhas em vez de ~25
%%

## 2. Statistics — Aggregations (sum, avg, min, max, stats)

```queryjs
const dailies = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily')

if (dailies.length === 0) {
    kb.paragraph("Nenhum daily note encontrado com tag type/journal/daily")
} else {
    const sleepValues = dailies
        .where(p => p.life_track_sleep_quality !== undefined)
        .map(p => p.life_track_sleep_quality)

    kb.header(3, "Sleep Quality Stats")
    kb.table(
        ["Metric", "Value"],
        [
            ["Total entries", sleepValues.length],
            ["Sum", sleepValues.sum()],
            ["Average", sleepValues.avg().toFixed(1)],
            ["Min", sleepValues.min()],
            ["Max", sleepValues.max()],
        ]
    )

    // Alternatively, get everything at once with stats()
    const s = sleepValues.stats()
    kb.paragraph(`stats() → sum: ${s.sum}, avg: ${s.avg.toFixed(1)}, min: ${s.min}, max: ${s.max}, count: ${s.count}`)
}
```

%%
ESPERADO:
- Tabela com 5 linhas: Total entries 7, Sum 25, Average 3.6, Min 2, Max 5
- Valores calculados a partir de life_track_sleep_quality dos 7 daily notes de data/
- Linha extra: "stats() → sum: 25, avg: 3.6, min: 2, max: 5, count: 7"
%%

## 3. Progress Bars — kb.ui.table + kb.ui.progressBar

```queryjs
const dailies = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily')
    .where(p => p.life_track_sleep_quality !== undefined)
    .sort(p => p.file.basename)

const s = dailies.map(p => kb.number(p.life_track_sleep_quality)).stats()

kb.header(3, "Daily Metrics Overview")
kb.ui.table(
    ["Day", "Sleep", "Energy", "Mood"],
    dailies.map(p => {
        const sleep = kb.number(p.life_track_sleep_quality)
        const energy = kb.number(p.life_track_energy)
        const mood = kb.number(p.life_track_mood)
        return [
            p.file.basename.replace('daily-2026-02-', '02/'),
            kb.ui.progressBar(sleep, 5),
            kb.ui.progressBar(energy, 5),
            kb.ui.progressBar(mood, 5),
        ]
    }),
    {
        striped: true,
        align: ['left', 'center', 'center', 'center'],
        footer: ['Average', s.avg.toFixed(1), '', ''],
    }
)
```

%%
ESPERADO:
- Tabela com 7 linhas (02/09 ... 02/15) + footer com media
- Linhas alternadas com fundo levemente diferente (striped)
- Colunas Sleep, Energy, Mood centralizadas com barras unicode
- Footer com "Average" e o valor medio de sleep: 3.6
%%

## 4. Status Cards — kb.ui.statusCards

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status !== undefined)

kb.header(3, `All Items by Status (${pages.length})`)

kb.ui.statusCards(
    pages.map(p => ({
        title: p.file.basename,
        status: p.status,
        subtitle: p.file.tags.length > 0 ? p.file.tags.join(' ') : undefined,
    })).array()
)
```

%%
ESPERADO:
- "All Items by Status (8)": um card para cada nota com status
- active: project-kokobrain, bug-login-timeout, 18-frontmatter, 21-combined-stress
- planning: project-garden; completed: bug-css-overflow; backlog: task-refactor-store; todo: 19-meta-bind
- Badge colorido do lado direito com nome do status
- Tags em texto menor abaixo do nome
%%

## 5. DataArray Advanced Methods

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)

kb.header(3, "DataArray Method Tests")

// .some() / .every() / .none()
const hasTags = pages.some(p => p.file.tags.length > 0)
const allHaveTags = pages.every(p => p.file.tags.length > 0)
const noneEmpty = pages.none(p => p.file.basename === '')

kb.paragraph(`some() have tags: ${hasTags}`)
kb.paragraph(`every() have tags: ${allHaveTags}`)
kb.paragraph(`none() have empty name: ${noneEmpty}`)

// .find() / .findIndex()
const found = pages.find(p => p.file.basename.includes('project'))
kb.paragraph(`find('project'): ${found ? found.file.basename : 'not found'}`)

const idx = pages.findIndex(p => p.file.basename.includes('project'))
kb.paragraph(`findIndex('project'): ${idx}`)

// .flatMap()
const allTagsFlat = pages.flatMap(p => p.file.tags)
kb.paragraph(`flatMap tags count: ${allTagsFlat.length}`)
kb.paragraph(`distinct tags: ${allTagsFlat.distinct().join(', ')}`)

// .slice()
const sliced = pages.slice(0, 3)
kb.paragraph(`slice(0,3) length: ${sliced.length}`)

// .includes()
const firstPage = pages.first()
kb.paragraph(`includes(first page): ${pages.includes(firstPage)}`)
```

%%
ESPERADO:
- some() have tags: true (pelo menos uma nota tem tags)
- every() have tags: false (a maioria das notas de teste nao tem tags)
- none() have empty name: true
- find('project'): project-garden; findIndex('project'): 36 (24 notas de teste + 2 bugs + 7 dailies + 3 meetings vem antes)
- flatMap tags count: 36
- distinct: as 19 tags unicas
- slice: retorna 3 elementos
- includes: true
%%

## 6. DVDateTime — Formatting and Comparison

```queryjs
const d1 = kb.date("2026-02-13")
const d2 = kb.date("2026-02-15")

kb.header(3, "Date Formatting")
kb.paragraph(`toISODate: ${d1.toISODate()}`)
kb.paragraph(`toFormat('yyyy/MM/dd'): ${d1.toFormat('yyyy/MM/dd')}`)
kb.paragraph(`toFormat('dd-MM-yyyy'): ${d1.toFormat('dd-MM-yyyy')}`)

kb.header(3, "Date Comparison")
kb.paragraph(`d1 < d2: ${d1 < d2}`)
kb.paragraph(`d1 > d2: ${d1 > d2}`)
kb.paragraph(`d1 == d2: ${d1.valueOf() === d2.valueOf()}`)
kb.paragraph(`hasSame day: ${d1.hasSame(d2, 'day')}`)
kb.paragraph(`hasSame month: ${d1.hasSame(d2, 'month')}`)
kb.paragraph(`hasSame year: ${d1.hasSame(d2, 'year')}`)

kb.header(3, "Date Arithmetic")
const nextWeek = d1.plus({ days: 7 })
const lastMonth = d1.minus({ months: 1 })
kb.paragraph(`+7 days: ${nextWeek.toISODate()}`)
kb.paragraph(`-1 month: ${lastMonth.toISODate()}`)
kb.paragraph(`Start of week: ${d1.startOf('week').toISODate()}`)
kb.paragraph(`Start of month: ${d1.startOf('month').toISODate()}`)
kb.paragraph(`Start of year: ${d1.startOf('year').toISODate()}`)
```

%%
ESPERADO:
- toISODate: 2026-02-13
- toFormat yyyy/MM/dd: 2026/02/13
- toFormat dd-MM-yyyy: 13-02-2026
- d1 < d2: true
- d1 > d2: false
- hasSame day: false, month: true, year: true
- +7 days: 2026-02-20
- -1 month: 2026-01-13
- Start of week: 2026-02-09
- Start of month: 2026-02-01
- Start of year: 2026-01-01
%%

## 7. Timeline — kb.ui.timeline

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.created !== undefined)
    .sort(p => {
        const c = p.created
        return typeof c.ts !== 'undefined' ? c.ts : 0
    }, 'desc')

kb.header(3, `Timeline (${pages.length} notes)`)

kb.ui.timeline(
    pages.map(p => {
        const c = p.created
        const dateStr = typeof c.toISODate === 'function'
            ? c.toISODate()
            : String(c).split(/[T ]/)[0]
        return {
            date: dateStr,
            title: p.file.basename,
            subtitle: p.file.tags.length > 0
                ? p.file.tags.slice(0, 2).join(' ')
                : undefined,
        }
    }).array()
)
```

%%
ESPERADO:
- Lista cronologica reversa agrupada por data
- Cada data como header com borda inferior
- Cada nota como item com dot roxo + nome + tags
- "Timeline (16 notes)": as 15 notas de data/ + 18-frontmatter
- Datas: 2026-02-15, 2026-02-14, 2026-02-13 (daily + standup + retro), 2026-02-12, 2026-02-11, 2026-02-10 (daily + planning + bug-login-timeout), 2026-02-09, 2026-02-03, 2026-02-01, 2026-01-28, 2026-01-15, 2024-01-15 (18-frontmatter)
%%

## 8. Heatmap — kb.ui.heatmap

```queryjs
const dailies = kb.pages(`"${kb.current().file.folder}"`).whereTag('type/journal/daily')
    .where(p => p.created !== undefined)
    .sort(p => p.created)

if (dailies.length === 0) {
    kb.paragraph("No daily notes found")
} else {
    kb.header(3, "Sleep Quality Heatmap")

    kb.ui.heatmap(dailies, {
        value: p => kb.number(p.life_track_sleep_quality),
        label: p => {
            const c = p.created
            return typeof c.toISODate === 'function' ? c.toISODate().slice(5) : ''
        },
        tooltip: p => `${p.file.basename}: ${kb.number(p.life_track_sleep_quality)}/5`,
        max: 5,
    })
}
```

%%
ESPERADO:
- Grid horizontal de quadrados coloridos (7 quadrados, 1 por dia, 02-09 a 02-15)
- Valores: 4, 3, 2, 5, 3, 4, 4
- Cor varia de cinza (0) a verde (5) baseado em sleep_quality
- Cada quadrado mostra o valor numerico e a data
- Tooltip com nome do arquivo e valor
- Legenda abaixo: Low [cinza...verde] High
- Resultado identico ao Test 8 antigo, mas com ~10 linhas em vez de ~45
%%

## 9. Cross-Reference — Related Notes

```queryjs
const current = kb.current()
if (!current) {
    kb.paragraph("Current page not found in index")
} else {
    const myTags = current.file.tags
    if (myTags.length === 0) {
        kb.paragraph("This file has no tags — cannot find related notes")
    } else {
        const related = kb.pages(`"${kb.current().file.folder}"`)
            .where(p => p.file.path !== current.file.path)
            .where(p => p.file.tags.some(t => myTags.includes(t)))
            .sort(p => {
                const shared = p.file.tags.filter(t => myTags.includes(t)).length
                return -shared
            })
            .limit(10)

        kb.header(3, `Related Notes (${related.length})`)

        if (related.length === 0) {
            kb.paragraph("No related notes found")
        } else {
            kb.table(
                ["Note", "Shared Tags", "Count"],
                related.map(p => {
                    const shared = p.file.tags.filter(t => myTags.includes(t))
                    return [p.file.link, shared.join(', '), shared.length]
                })
            )
        }
    }
}
```

%%
ESPERADO:
- Este arquivo tem as tags area/dev e team/engineering (frontmatter)
- "Related Notes (3)": project-kokobrain (area/dev), meeting-standup-feb13 e meeting-retro-feb13 (team/engineering), Count 1 cada
- Colunas: Note (link), Shared Tags (quais tags em comum), Count
- Sem tags no arquivo: mensagem "This file has no tags"
%%

## 10. Multi-Sort and Reverse

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.created !== undefined)

// Sort ascending by created date
const ascending = pages.sort(p => {
    const c = p.created
    return typeof c.ts !== 'undefined' ? c.ts : 0
})

kb.header(4, "Oldest First")
kb.table(
    ["Note", "Created"],
    ascending.limit(5).map(p => [
        p.file.link,
        typeof p.created.toISODate === 'function' ? p.created.toISODate() : String(p.created)
    ])
)

// Sort descending
const descending = pages.sort(p => {
    const c = p.created
    return typeof c.ts !== 'undefined' ? c.ts : 0
}, 'desc')

kb.header(4, "Newest First")
kb.table(
    ["Note", "Created"],
    descending.limit(5).map(p => [
        p.file.link,
        typeof p.created.toISODate === 'function' ? p.created.toISODate() : String(p.created)
    ])
)
```

%%
ESPERADO:
- Primeira tabela: 18-frontmatter (2024-01-15), project-kokobrain (2026-01-15), bug-css-overflow (2026-01-28), project-garden (2026-02-01), task-refactor-store (2026-02-03)
- Segunda tabela: daily-2026-02-15, daily-2026-02-14, depois 3 notas de 2026-02-13 (daily, retro, standup)
- Ambas limitadas a 5 resultados
%%

## 11. Tag Cloud — kb.ui.tagCloud

```queryjs
const allTags = kb.pages(`"${kb.current().file.folder}"`).file.tags.array().flat()

kb.header(3, `Tag Cloud (${kb.array(allTags).distinct().length} unique tags)`)
kb.ui.tagCloud(allTags)
```

%%
ESPERADO:
- Tags como chips com tamanho proporcional a frequencia
- Tags mais frequentes: maiores e mais opacas
- Tags menos frequentes: menores e mais transparentes
- Cada chip mostra "tag (count)"
- Header "Tag Cloud (19 unique tags)"; maior chip: type/journal/daily (7)
- Resultado identico ao Test 11 antigo, mas com 2 linhas em vez de ~25
%%

## 12. Multiple Blocks Interacting via DOM

```queryjs
kb.header(3, "Block A: File Count")
const count = kb.pages(`"${kb.current().file.folder}"`).length
kb.paragraph(`There are ${count} files in this folder.`)
```

```queryjs
kb.header(3, "Block B: Tag Summary")
const tags = kb.pages(`"${kb.current().file.folder}"`).file.tags.distinct()
kb.paragraph(`There are ${tags.length} unique tags: ${tags.sort(t => t).join(', ')}`)
```

```queryjs
kb.header(3, "Block C: Status Summary")
const statuses = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status !== undefined)
    .groupBy(p => p.status)

for (const group of statuses) {
    kb.paragraph(`${group.key}: ${group.rows.length} note(s)`)
}
```

%%
ESPERADO:
- 3 blocos independentes, cada um renderiza seu conteudo
- Block A: "There are 39 files in this folder."
- Block B: "There are 19 unique tags: ..." em ordem alfabetica
- Block C: active: 4, todo: 1, completed: 1, planning: 1, backlog: 1 (ordem da primeira ocorrencia)
- Cada bloco e independente — cursor em um nao afeta os outros
%%

## 13. kb.array() Wrapping and Chaining

```queryjs
// Wrap raw array
const raw = [5, 3, 8, 1, 9, 2, 7]
const da = kb.array(raw)

kb.header(3, "kb.array() Tests")
kb.paragraph(`Original: ${da.join(', ')}`)
kb.paragraph(`Sorted asc: ${da.sort(x => x).join(', ')}`)
kb.paragraph(`Sorted desc: ${da.sort(x => x, 'desc').join(', ')}`)
kb.paragraph(`Where > 4: ${da.where(x => x > 4).join(', ')}`)
kb.paragraph(`First: ${da.sort(x => x).first()}`)
kb.paragraph(`Last: ${da.sort(x => x).last()}`)
kb.paragraph(`Length: ${da.length}`)
kb.paragraph(`isArray: ${kb.isArray(da)}`)

// Chaining
const result = kb.array([10, 20, 30, 40, 50])
    .where(x => x > 15)
    .map(x => x * 2)
    .limit(2)
kb.paragraph(`Chain (>15, *2, limit 2): ${result.join(', ')}`)
```

%%
ESPERADO:
- Original: 5, 3, 8, 1, 9, 2, 7
- Sorted asc: 1, 2, 3, 5, 7, 8, 9
- Sorted desc: 9, 8, 7, 5, 3, 2, 1
- Where > 4: 5, 8, 9, 7
- First: 1
- Last: 9
- Length: 7
- isArray: true
- Chain: 40, 60
%%

## 14. Frontmatter Date Auto-Conversion

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.created !== undefined)
    .limit(5)

kb.header(3, "Date Type Detection")
kb.table(
    ["Note", "Created Type", "Year", "Month", "Day", "ISO"],
    pages.map(p => {
        const c = p.created
        const type = c && typeof c.year !== 'undefined' ? 'DVDateTime' : typeof c
        return [
            p.file.link,
            type,
            c && c.year ? c.year : '?',
            c && c.month ? c.month : '?',
            c && c.day ? c.day : '?',
            c && typeof c.toISODate === 'function' ? c.toISODate() : String(c),
        ]
    })
)
```

%%
ESPERADO:
- 5 linhas, das 16 notas com created (15 de data/ + 18-frontmatter)
- Todas as datas do frontmatter (created: YYYY-MM-DD) sao auto-convertidas para DVDateTime
- Coluna "Created Type" mostra "DVDateTime"
- Year, Month, Day mostram valores corretos
- ISO mostra YYYY-MM-DD
- Demonstra que maybeParseDate() funciona na buildDVPage()
%%

## 15. Error Recovery — Partial Render

```queryjs
kb.header(3, "Before Error")
kb.paragraph("This paragraph renders before the error")
kb.list(["Item 1", "Item 2", "Item 3"])

// Force an error
const x = undefined
x.crash()

kb.paragraph("This will NOT render (after error)")
```

%%
ESPERADO:
- Header "Before Error" renderiza
- Paragrafo renderiza
- Lista com 3 items renderiza
- Depois: mensagem de erro inline "QueryJS Error: ..."
- O conteudo renderizado ANTES do erro e preservado
- Nao: o widget inteiro some — depende de como o catch funciona
  (na implementacao atual, o container ja tem o conteudo parcial + erro)
%%

## 16. Aggregate Methods — countBy, reduce, stats

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)

kb.header(3, "countBy — Tag Frequency")
const allTags = pages.flatMap(p => p.file.tags)
const tagCounts = allTags.countBy()
kb.table(
    ["Tag", "Count"],
    Object.entries(tagCounts).sort((a, b) => b[1] - a[1]).map(([tag, count]) => [tag, count])
)

kb.header(3, "countBy — Status Distribution")
const statusCounts = pages.where(p => p.status !== undefined).countBy(p => p.status)
kb.table(
    ["Status", "Count"],
    Object.entries(statusCounts).map(([status, count]) => [status, count])
)

kb.header(3, "reduce — Total File Size")
const totalSize = pages.reduce((acc, p) => acc + p.file.size, 0)
kb.paragraph(`Total folder size: ${(totalSize / 1024).toFixed(1)} KB across ${pages.length} files`)

kb.header(3, "Aggregate with key function")
const avgSize = pages.avg(p => p.file.size)
const minSize = pages.min(p => p.file.size)
const maxSize = pages.max(p => p.file.size)
kb.paragraph(`File sizes → avg: ${avgSize.toFixed(0)} bytes, min: ${minSize}, max: ${maxSize}`)
```

%%
ESPERADO:
- Tabela de tags com contagem: type/journal/daily 7, depois team/engineering, type/meeting e meeting com 3, ... (19 tags)
- Tabela de status: active 4, todo 1, completed 1, planning 1, backlog 1
- Total folder size em KB "across 39 files"
- Avg/min/max file sizes
- Demonstra countBy(), reduce(), avg(), min(), max() com key functions
%%

## 17. Enhanced Tables — kb.ui.table (align, striped, footer, rowStyle)

```queryjs
const pages = kb.pages(`"${kb.current().file.folder}"`)
    .where(p => p.status !== undefined || p.file.tags.length > 0)

kb.header(3, "Styled Table — Alignment + Striping + Footer")
kb.ui.table(
    ["Note", "Status", "Tags", "Size"],
    pages.map(p => [
        p.file.link,
        p.status || '—',
        p.file.tags.length,
        p.file.size,
    ]),
    {
        align: ['left', 'center', 'right', 'right'],
        striped: true,
        footer: [
            `${pages.length} notes`,
            '',
            pages.sum(p => p.file.tags.length),
            `${(pages.sum(p => p.file.size) / 1024).toFixed(1)} KB`,
        ],
    }
)

kb.header(3, "Conditional Row Styling")
kb.ui.table(
    ["Note", "Status"],
    pages.map(p => [p.file.basename, p.status || 'none']),
    {
        rowStyle: (row) => {
            if (row[1] === 'active') return 'rgba(72,187,120,0.08)'
            if (row[1] === 'planning') return 'rgba(66,153,225,0.08)'
            return null
        },
    }
)
```

%%
ESPERADO:
- Primeira tabela:
  - Note alinhado a esquerda, Status centralizado, Tags e Size a direita
  - Linhas alternadas com fundo levemente diferente
  - 20 linhas: as 19 notas com tags + 19-meta-bind (so status)
  - Footer com "20 notes", 36 tags e o total de tamanho em KB
  - Footer com borda superior mais grossa e texto bold
- Segunda tabela:
  - 4 linhas com status "active" tem fundo verde claro
  - 1 linha com status "planning" (project-garden) tem fundo azul claro
  - Demais sem fundo especial
%%

## 18. Dashboard Completo — Combinando kb.ui + Aggregates

```queryjs
const all = kb.pages(`"${kb.current().file.folder}"`)
const dailies = all.where(p => p.file.tags.some(t => t === 'type/journal/daily'))
const withStatus = all.where(p => p.status !== undefined)

// Cards com aggregates
kb.ui.cards([
    { label: 'Total Notes', value: all.length, color: 'blue', icon: '📝' },
    { label: 'Daily Notes', value: dailies.length, color: 'green', icon: '📅' },
    { label: 'Avg Sleep', value: dailies.avg(p => kb.number(p.life_track_sleep_quality)).toFixed(1), color: 'purple', icon: '😴' },
    { label: 'Best Sleep', value: dailies.max(p => kb.number(p.life_track_sleep_quality)), color: 'yellow', icon: '⭐' },
], { columns: 4 })

// Status cards com badge
kb.header(3, "Projects")
kb.ui.statusCards(
    withStatus.map(p => ({
        title: p.file.basename,
        status: p.status,
        subtitle: `${p.file.tags.length} tags`,
    })).array()
)

// Sleep heatmap
kb.header(3, "Sleep This Week")
kb.ui.heatmap(dailies, {
    value: p => kb.number(p.life_track_sleep_quality),
    label: p => p.file.basename.replace('daily-2026-02-', ''),
    max: 5,
})

// Metrics table with progress bars, striping, and footer
kb.header(3, "Daily Breakdown")
kb.ui.table(
    ["Day", "Sleep", "Energy", "Mood"],
    dailies.sort(p => p.file.basename).map(p => [
        p.file.basename.replace('daily-2026-02-', '02/'),
        kb.ui.progressBar(kb.number(p.life_track_sleep_quality), 5),
        kb.ui.progressBar(kb.number(p.life_track_energy), 5),
        kb.ui.progressBar(kb.number(p.life_track_mood), 5),
    ]),
    {
        striped: true,
        align: ['left', 'center', 'center', 'center'],
        footer: [
            `${dailies.length} days`,
            `avg ${dailies.avg(p => kb.number(p.life_track_sleep_quality)).toFixed(1)}`,
            `avg ${dailies.avg(p => kb.number(p.life_track_energy)).toFixed(1)}`,
            `avg ${dailies.avg(p => kb.number(p.life_track_mood)).toFixed(1)}`,
        ],
    }
)

// Tag cloud
kb.header(3, "Tags")
kb.ui.tagCloud(all.flatMap(p => p.file.tags).array())
```

%%
ESPERADO:
- Dashboard completo com:
  1. 4 cards: Total Notes 39, Daily Notes 7, Avg Sleep 3.6, Best Sleep 5
  2. 8 status cards com badges (active, planning, completed, backlog, todo)
  3. Heatmap de sleep quality (7 quadrados coloridos + legenda)
  4. Tabela com progress bars para sleep/energy/mood; footer "7 days", "avg 3.6", "avg 3.4", "avg 4.0"
  5. Tag cloud com todas as tags desta pasta
- Tudo em um unico bloco, mostrando o poder da API combinada
- Nenhum document.createElement() necessario!
%%

```

---

## `data/bug-css-overflow.md`

```markdown
---
title: Bug - CSS Overflow
status: completed
priority: medium
tags:
  - bug
  - frontend
assignee: Ana
progress: 100
due: 2026-02-05
created: 2026-01-28
---

# Bug: CSS Overflow

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Sidebar de teste com scroll horizontal em telas pequenas. Corrigido.

```

---

## `data/bug-login-timeout.md`

```markdown
---
title: Bug - Login Timeout
status: active
priority: high
tags:
  - bug
  - backend
assignee: Diego
progress: 40
due: 2026-02-20
created: 2026-02-10
---

# Bug: Login Timeout

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Login de teste expira depois de 30 segundos.

```

---

## `data/daily-2026-02-09.md`

```markdown
---
created: 2026-02-09
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 5
life_track_health_meditation: 2
life_track_health_exercices: 0
---

# Daily 2026-02-09

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.


```

---

## `data/daily-2026-02-10.md`

```markdown
---
created: 2026-02-10
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 4
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 3
life_track_health_exercices: 4
---

# Daily 2026-02-10

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Reuniao do dia: [[meeting-planning-feb10]]

```

---

## `data/daily-2026-02-11.md`

```markdown
---
created: 2026-02-11
tags:
  - type/journal/daily
life_track_sleep_quality: 2
life_track_energy: 2
life_track_mood: 3
life_track_health_water: 3
life_track_health_meditation: 0
life_track_health_exercices: 0
---

# Daily 2026-02-11

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Dia mais fraco da semana.

```

---

## `data/daily-2026-02-12.md`

```markdown
---
created: 2026-02-12
tags:
  - type/journal/daily
life_track_sleep_quality: 5
life_track_energy: 5
life_track_mood: 5
life_track_health_water: 5
life_track_health_meditation: 4
life_track_health_exercices: 5
---

# Daily 2026-02-12

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Dia mais forte da semana.

```

---

## `data/daily-2026-02-13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/journal/daily
life_track_sleep_quality: 3
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 2
life_track_health_exercices: 3
---

# Daily 2026-02-13

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Reunioes do dia:
- [[meeting-standup-feb13]]
- [[meeting-retro-feb13]]

```

---

## `data/daily-2026-02-14.md`

```markdown
---
created: 2026-02-14
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 4
life_track_mood: 4
life_track_health_water: 4
life_track_health_meditation: 3
life_track_health_exercices: 2
---

# Daily 2026-02-14

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.


```

---

## `data/daily-2026-02-15.md`

```markdown
---
created: 2026-02-15
tags:
  - type/journal/daily
life_track_sleep_quality: 4
life_track_energy: 3
life_track_mood: 4
life_track_health_water: 3
life_track_health_meditation: 1
life_track_health_exercices: 0
---

# Daily 2026-02-15

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.


```

---

## `data/meeting-planning-feb10.md`

```markdown
---
created: 2026-02-10
tags:
  - type/meeting
  - meeting
  - team/product
---

# Sprint Planning 10/02

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Referencia: [[daily-2026-02-10]]

```

---

## `data/meeting-retro-feb13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/meeting
  - meeting
  - team/engineering
---

# Retro 13/02

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Referencia: [[daily-2026-02-13]]

```

---

## `data/meeting-standup-feb13.md`

```markdown
---
created: 2026-02-13
tags:
  - type/meeting
  - meeting
  - team/engineering
---

# Standup 13/02

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Referencia: [[daily-2026-02-13]]

```

---

## `data/project-garden.md`

```markdown
---
title: Projeto Horta
status: planning
priority: 3
tags:
  - type/project
  - projeto
  - pessoal
assignee: Ana
progress: 25
due: 2026-04-30
created: 2026-02-01
---

# Projeto Horta

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

## Tasks
- [x] Escolher local na varanda
- [ ] Pesquisar vasos verticais
- [ ] Comprar terra e adubo
- [ ] Plantar sementes de tomate

```

---

## `data/project-kokobrain.md`

```markdown
---
title: Projeto Kokobrain
status: active
priority: 1
tags:
  - type/project
  - projeto
  - area/dev
assignee: Diego
progress: 60
due: 2026-03-31
created: 2026-01-15
---

# Projeto Kokobrain

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Exemplos de consulta: [[22-queryjs]]

## Tasks
- [x] Implementar file explorer
- [x] Implementar editor
- [x] Implementar backlinks
- [ ] Implementar graph view
- [ ] Implementar query blocks
- [ ] Implementar canvas

```

---

## `data/task-refactor-store.md`

```markdown
---
title: Task - Refatorar Store
status: backlog
priority: low
tags:
  - task
  - frontend
assignee: Carlos
progress: 0
due: 2026-03-01
created: 2026-02-03
---

# Task: Refatorar Store

> Nota de dados ficticia: existe so para os exemplos de consulta desta pasta (20-collection, 22, 23 e 24-queryjs). Os valores sao inventados.

Item parado no backlog.

```

