# testes-delegua

Testes automatizados (grupo, teste, afirmar), escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`testes`).

Por ser escrito só em Delégua, o mesmo código serve às realizações `node` e `llvm` e ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)).

## Uso

```delegua
importar tudo como testes de "testes"
```

## Interface

A interface segue a do módulo `testes` embutido no [delegua-node](https://github.com/DesignLiquido/delegua-node) (`grupo`, `teste`, `afirmar` e o comando `testar`), para que o mesmo programa funcione em todas as realizações.

## Situação

Em construção: o pacote ainda não tem funções.
