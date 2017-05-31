# Pré-processamento arquivos SIM

Segue abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIM posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS. Exceções são explicadas quando necessário. 

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## TIPOBITO
* Nome: Tipo do óbito
* Referência: TIPOBITO.CNV
* Tipo: fator
* 0 : NA
* 9 : NA
* 1 : Fetal
* 2 : Não Fetal

## NATURAL
* Nome: naturalidade
* Referência: NATURAL.CNV
* Tipo: fator
* Nota: Preenchida conforme tabela constante no arquivo `NATURAL.CNV`. A tabela pode ser visualizada com `data(tabNaturalidade)`.
* Nota: é informado o país de naturalidade ou o estado de naturalidade se brasileiro.

## IDADEhoras, IDADEdias, IDADEmeses, IDADEanos
* Nome: Idade em horas, Idade em dias, Idade em anos
* Referência: IDADE.CNV
* Tipo: numérica
* Nota: a variável de idade conforme original no banco tem múltiplas medidas, armazenando idades em horas, dias, meses e anos. Optou-se por criar variáveis separadas para cada tipo de idade: `IDADEhoras`, `IDADEdias`, `IDADEmeses`, `IDADEanos`. Cada registro contém preenchimento para apenas uma destas variáveis, de acordo com a natura da idade informada no campo `IDADE` original.
* Nota: Valos iguais a zero indicam que o número subsequente da medida foi ignorado. Por exemplo, `IDADEanos == 0` significa que o indivíduo tem menos de um ano de idade e o número de mêses foi ignorado. `IDADEdias == 0` significa que o indivíduo tem menos de um dia de idade e que o número de horas foi ignorado.
* 000 : NA
* 999 : NA

## SEXO
* Nome: Sexo
* Referência: SEXO.CNV
* Tipo: fator
* 0 : NA
* 9 : NA
* 1 : Masculino
* 2 : Feminino

## RACACOR
* Nome: Raça ou cor
* Referência: RACACOR.CNV
* Tipo: fator
* 0, 6, 7, 8, 9 : NA
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## ESTCIV
* Nome: Estado civil
* Referência: ESTCIV.CNV
* Tipo: fator
* 0, 6, 7, 8, 9 : NA
* 1 : Solteiro
* 2 : Casado
* 3 : Viúvo
* 4 : Separado judicialmente
* 5 : União consensual

## ESC
* Nome: Escolaridade
* Referência: INSTRUC.CNV
* Tipo: fator
* 0, 6, 7, 9, A : NA
* 1 : Nenhuma
* 2: 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 e mais
* 8 : De 9 a 11 anos

## OCUP
* Nome: Ocupação
* Referência: OCUPA.CNV
* Tipo: fator
* Nota: Preenchida conforme tabela constante no arquivo `OCUPA.CNV`. A tabela pode ser visualizada com `data(tabOcupacao)`.
* Nota: A tabela de referência utilizada pelo DataSUS contém o mesmo código empregado para mais de uma ocupação. Por exemplo, o código "00200" refere-se às ocupações "APLICADOR SEM ESPECIFICACAO", "AUTONOMO", "CLASSIFICADOR SEM ESPECIFICACAO" entre outras, de modo simultâneo. Optou-se por realizar a junção do banco de acordo com o primeiro registro encontrado na tabela de referência.

## CODBAIRES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.

