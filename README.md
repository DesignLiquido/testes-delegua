# testes-delegua

Testes automatizados (`grupo`, `teste`, `afirmar`), escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`testes`).

Por ser escrito só em Delégua, o mesmo código serve ao `delegua` (delegua-node) e ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)). A interface segue a do módulo `testes` embutido no [delegua-node](https://github.com/DesignLiquido/delegua-node), então os mesmos arquivos de teste funcionam nos dois.

## Escrevendo testes

Arquivos `*.teste.delegua`:

```delegua
importar { grupo, teste, afirmar, antesDeCada } de "testes"

grupo("Calculadora", funcao() {
    var total = 0
    antesDeCada(funcao() { total = 0 })

    teste("soma", funcao() {
        total = total + 2
        afirmar.igual(2, total)
    })
})
```

- `grupo(nome, funcao)` e `teste(nome, funcao)`; grupos podem conter grupos (o nome aparece como `Externo > Interno`).
- `grupoPular`, `grupoApenas`, `testePular`, `testeApenas` (no delegua-node: `grupo.pular`, `teste.apenas`...).
- Ganchos: `antesDeCada`, `depoisDeCada` (valem também para grupos internos), `antesDeTodos`, `depoisDeTodos`.
- `afirmar.igual(esperado, obtido)`, `afirmar.diferente(a, b)`, `afirmar.verdadeiro(valor)`, `afirmar.falso(valor)`, `afirmar.nulo(valor)`, `afirmar.erro(funcao)` (a função precisa lançar um erro), e `lancarErro(mensagem)`.
- Um erro de execução dentro de `teste(...)` faz o teste falhar com a mensagem do erro.

## Executando

```sh
deldel testar [diretorio] [--interpretador comando]
# ou, com qualquer interpretador:
delegua caminho/para/testes-delegua/fontes/testar.delegua -- [diretorio] [--interpretador comando]
```

O executor procura arquivos `*.teste.delegua` no diretório (padrão: o atual), ignorando `node_modules`, `pacotes`, `cobertura`, `coverage`, `dist` e nomes iniciados por `.`. Cada arquivo é executado com o interpretador de `--interpretador`, senão o da variável `TESTES_INTERPRETADOR`, senão o `deldel` (se estiver no `PATH`), senão o `delegua`. O diretório de trabalho dos testes é o diretório de onde o executor foi chamado. O relatório segue o do `delegua testar`:

```text
testes\calculadora.teste.delegua ..F

======================================================================
FALHAS
======================================================================

FALHOU: testes\calculadora.teste.delegua :: Calculadora > divisão
  Erro de asserção: Esperava 2, mas obteve 3.
  Tempo: 0ms

======================================================================
3 testes em 1 arquivo: 2 passaram, 1 falhou em 1ms
```

O código de saída é 1 quando algo falha. Erros fora de `teste(...)` (inclusive de sintaxe ou de importação) aparecem como `ERRO DE EXECUÇÃO` do arquivo.

### Como funciona

Para cada arquivo, o executor cria ao lado dele um programa auxiliar (`.executor-<nome>`, apagado em seguida) que o importa dentro de `tente` e executa esse programa com o interpretador escolhido. O módulo `testes` escreve uma linha por resultado na saída, que o executor lê:

```text
##testes##|resultado|<passou|falhou|pulado>|<grupo>|<teste>|<milissegundos>|<mensagem>
##testes##|erroArquivo|<mensagem>
##testes##|fim|
```

Os campos são codificados como componentes de URL. As demais linhas (saída dos próprios testes) são ignoradas.

## Testes do pacote

```sh
deldel fontes/testar.delegua testes
```

`exemplos/` tem arquivos que falham de propósito, para ver o relatório (`deldel fontes/testar.delegua exemplos`).

### Com o delegua

No delegua-node, `importar ... de "testes"` usa o módulo `testes` embutido, e não este pacote; esse módulo não escreve as linhas de protocolo, então o executor deste pacote com `--interpretador delegua` não vê os resultados (relata 0 testes). No delegua-node, use `delegua testar`: os mesmos arquivos de teste funcionam, pois a interface é a mesma.

## Diferenças em relação ao delegua-node

- `grupo.pular(...)`/`teste.apenas(...)` viram `grupoPular(...)`/`testeApenas(...)`: em Delégua, funções não têm propriedades.
- Não há relatório de cobertura.
- Mensagens de asserção usam a escrita de Delégua (`verdadeiro`, `nulo`), e não a de JavaScript (`true`, `null`).
