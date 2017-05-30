# Pré-processamento arquivos SIM

Segue abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIM posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS. Exceções são explicadas quando necessário. 

## TIPOBITO
* Referência: TIPOBITO.CNV
* 0 : NA
* 9 : NA
* 1 : Fetal
* 2 : Não Fetal

## NATURAL
* Referência: NATURAL.CNV
* Nota: Conforme tabela constante no arquivo `natural.cnv`. A tabela pode ser visualizada com `data(tabNaturalidade)`

## IDADEhoras, IDADEdias, IDADEmeses, IDADEanos
* Referência: IDADE.CNV
* Nota: a variável de idade conforme original no banco tem múltiplas medidas, armazenando idades em horas, dias, meses e anos. Optou-se por criar variáveis separadas para cada tipo de idade: `IDADEhoras`, `IDADEdias`, `IDADEmeses`, `IDADEanos`. Cada registro contém preenchimento para apenas uma destas variáveis, de acordo com a natura da idade informada no campo `IDADE` original.
* Nota: Valos iguais a zero indicam que o número subsequente da medida foi ignorado. Por exemplo, `IDADEanos == 0` significa que o indivíduo tem menos de um ano de idade e o número de mêses foi ignorado. `IDADEdias == 0` significa que o indivíduo tem menos de um dia de idade e que o número de horas foi ignorado.
* 000 : NA
* 999 : NA

