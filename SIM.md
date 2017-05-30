# Pré-processamento arquivos SIM

Segue abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIM posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS. Exceções são explicadas quando necessário. 

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## TIPOBITO
* Referência: TIPOBITO.CNV
* Tipo: fator
* 0 : NA
* 9 : NA
* 1 : Fetal
* 2 : Não Fetal

## NATURAL
* Referência: NATURAL.CNV
* Tipo: fator
* Nota: Conforme tabela constante no arquivo `natural.cnv`. A tabela pode ser visualizada com `data(tabNaturalidade)`

## IDADEhoras, IDADEdias, IDADEmeses, IDADEanos
* Referência: IDADE.CNV
* Tipo: numérica
* Nota: a variável de idade conforme original no banco tem múltiplas medidas, armazenando idades em horas, dias, meses e anos. Optou-se por criar variáveis separadas para cada tipo de idade: `IDADEhoras`, `IDADEdias`, `IDADEmeses`, `IDADEanos`. Cada registro contém preenchimento para apenas uma destas variáveis, de acordo com a natura da idade informada no campo `IDADE` original.
* Nota: Valos iguais a zero indicam que o número subsequente da medida foi ignorado. Por exemplo, `IDADEanos == 0` significa que o indivíduo tem menos de um ano de idade e o número de mêses foi ignorado. `IDADEdias == 0` significa que o indivíduo tem menos de um dia de idade e que o número de horas foi ignorado.
* 000 : NA
* 999 : NA

## SEXO
* Referência: SEXO.CNV
* Tipo: fator
* 0 : NA
* 9 : NA
* 1 : Masculino
* 2 : Feminino

## RACACOR
* Referência: RACACOR.CNV
* Tipo: fator
* 0, 6, 7, 8, 9 : NA
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## ESTCIV
* Referência: ESTCIV.CNV
* Tipo: fator
* 0, 6, 7, 8, 9 : NA
* 1 : Solteiro
* 2 : Casado
* 3 : Viúvo
* 4 : Separado judicialmente
* 5 : União consensual