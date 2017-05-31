# Pré-processamento arquivos SIM

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIM posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `OBITO.DEF`. Situações de exceção são explicadas quando necessário.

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
* Referência: OCUPA.CNV e CBO2002.CNV
* Tipo: fator
* Nota: Para óbitos até 2005 incluso, segue-se o arquivo `OCUPA.CNV`. Para óbitos à partir de 2006, segue-se a tabela `CBO2002.CNV`.
* As tabelas podem ser visualizadas com `data(tabOcupacao)` e `data(tabCBO)`.
* Nota: A tabela de referência `OCUPA.CNV` utilizada pelo DataSUS contém o mesmo código empregado para mais de uma ocupação. Por exemplo, o código "00200" refere-se às ocupações "APLICADOR SEM ESPECIFICACAO", "AUTONOMO", "CLASSIFICADOR SEM ESPECIFICACAO" entre outras, de modo simultâneo. Optou-se por realizar a junção do banco de acordo com o primeiro registro encontrado na tabela de referência. Este caso aplica-se apenas para óbitos até 2005 incluso.

## CODBAIRES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.

## CODMUNRES
* Nome: Código do município de residência
* Tipo: numérico
* Nota: código de 6 caracteres (sem dígito verificador)

## COMUNSVOIM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTRECORIG
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTRECORIGA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTREGCART
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUMREGCART
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## SEMAGESTAC
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## SERIESCFAL
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## SERIESCMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPMORTEOCO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTCONINV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ALTCAUSA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CODCART
* Nome: Código do cartório
* Tipo: string

## CODMUNCART
* Nome: Código do cartório
* Tipo: numérico
* Nota: código de 6 caracteres (sem dígito verificador)

## ESC2010
* Nome: Código do município de residência
* Tipo: numérico
* Nota: código de 6 caracteres (sem dígito verificador)

## LOCOCOR
* Nome: Local de ocorrência do óbito
* Referência: LOCOCOR.CNV
* Tipo: fator
* 9 : NA
* 1 : Hospital
* 2 : Outro estabelecimento de saúde
* 3 : Domicílio
* 4 : Via pública
* 5 : Outros

## CODMUNOCOR
* Nome: Código do município de ocorrência do óbito
* Tipo: numérico
* Nota: código de 6 caracteres (sem dígito verificador)

## IDADEMAE
* Nome: Idade da mãe
* Tipo: numérica
* Nota: o arquivo de referência `IDADEMAE.CNV` estabelece a criação de faixas etárias. Optou-se por manter a observação em sua medida original.
* 0 : NA

## ESCMAE
* Nome: Escolaridade da mãe
* Referência: INSTRUC.CNV
* Tipo: fator
* 0, 6, 7, 9, A : NA
* 1 : Nenhuma
* 2 : 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 e mais
* 8 : De 9 a 11 anos

## OCUPMAE
* Nome: Ocupação da mãe
* Referência: OCUPA.CNV e CBO2002.CNV
* Tipo: fator
* Nota: Para óbitos até 2005 incluso, segue-se o arquivo `OCUPA.CNV`. Para óbitos à partir de 2006, segue-se a tabela `CBO2002.CNV`.
* As tabelas podem ser visualizadas com `data(tabOcupacao)` e `data(tabCBO)`.
* Nota: A tabela de referência `OCUPA.CNV` utilizada pelo DataSUS contém o mesmo código empregado para mais de uma ocupação. Por exemplo, o código "00200" refere-se às ocupações "APLICADOR SEM ESPECIFICACAO", "AUTONOMO", "CLASSIFICADOR SEM ESPECIFICACAO" entre outras, de modo simultâneo. Optou-se por realizar a junção do banco de acordo com o primeiro registro encontrado na tabela de referência. Este caso aplica-se apenas para óbitos até 2005 incluso.

## QTDFILVIVO
* Nome: Quantidade de filhos vivos
* Tipo: numérica

## QTDFILMORT
* Nome: Quantidade de filhos mortos
* Tipo: numérica

## GRAVIDEZ
* Nome: Gravidez
* Referência: GRAVIDEZ.CNV
* Tipo: fator
* 9 : NA
* 1 : Única
* 2 : Dupla
* 3 : Tríplice e mais

## GESTACAO
* Nome: Gestação
* Referência: GESTACAO.CNV
* Tipo: fator
* 0, 9 : NA
* A : 21 a 27 semanas
* 1 : Menos de 22 semanas
* 2 : 22 a 27 semanas
* 3 : 28 a 31 semanas
* 4 : 32 a 36 semanas
* 5 : 37 a 41 semanas
* 6 : 42 semanas e mais
* 7 : 28 semanas e mais
* 8 : 28 a 36 semanas

## PARTO
* Nome: Parto
* Referência: PARTO.CNV
* Tipo: fator
* 0, 3, 4, 5, 6 ,7 ,8 ,9 : NA
* 1 : Vaginal
* 2 : Cesáreo

## OBITOPARTO
* Nome: Óbito no parto
* Referência: OBITOPARTO.CNV
* Tipo: fator
* Nota: Os códigos 0, 5, 6, 7, 8 e 9 são atribuidos como "Erro" no arquivo `OBITOPARTO.CNV`, Optou-se por considerá-los como NA.
* 0, 4, 5, 6 ,7 ,8 ,9 : NA
* 1 : Antes
* 2 : Durante
* 3 : Depois

## PESO
* Nome: Peso
* Tipo: numérica
* Nota: o arquivo de referência `PESO.CNV` estabelece a criação de faixas de peso. Optou-se por manter a observação em sua medida original.
* 0 : NA

## OBITOGRAV
* Nome: Óbito na gravidez
* Referência: OBITOGRAV.CNV
* Tipo: fator
* 3, 4, 5, 6, 7, 8, 9 : NA
* 1 : Sim
* 2 : Não

## OBITOPUERP
* Nome: Óbito no puerpério
* Referência: OBITOPUERP.CNV
* Tipo: fator
* 4, 5, 6, 7, 8, 9 : NA
* 1 : De 0 a 42 dias
* 2 : De 43 dias a 1 ano
* 3 : Não

## ASSISTMED
* Nome: Assistência médica
* Referência: ASSISTMED.CNV
* Tipo: fator
* 9 : NA
* 1 : Sim
* 2 : Não

## EXAME
* Nome: Exame
* Referência: EXAME.CNV
* Tipo: fator
* 9 : NA
* 1 : Sim
* 2 : Não

## CIRURGIA
* Nome: Cirurgia
* Referência: CIRURGIA.CNV
* Tipo: fator
* 9 : NA
* 1 : Sim
* 2 : Não

## NECROPSIA
* Nome: Necropsia
* Referência: NECROPS.CNV
* 9 : NA
* 1 : Sim
* 2 : Não

## CAUSABAS, CAUSABAS_O
* Nome: Causa básica do óbito
* Tipo: fator
* Nota: Código CID-10

## LINHAA
* Nome: Linha A do atestado de óbito
* Tipo: fator

## LINHAB
* Nome: Linha A do atestado de óbito
* Tipo: fator

## LINHAC
* Nome: Linha A do atestado de óbito
* Tipo: fator

## LINHAD
* Nome: Linha A do atestado de óbito
* Tipo: fator

## LINHAII
* Nome: Linha II do atestado de óbito
* Tipo: fator

## CIRCOBITO
* Nome: Circunstância do óbito
* Referência: TIPOVIOL.CNV
* Tipo: fator
* 0, 5, 6, 7, 8, 9 : NA
* 1 : Acidente
* 2 : Suicídio
* 3 : Homicídio
* 4 : Outro

## ACIDTRAB
* Nome: Acidente de trabalho
* Referência: ACIDTRAB.CNV
* Tipo: fator
* 9 : NA
* 1 : Sim
* 2 : Não

## FONTE
* Nome: Fonte da informação
* Referência: FONTINFO.CNV
* Tipo: fator
* 9 : NA
* 1 : Boletim de Ocorrência
* 2 : Hospital
* 3 : Família
* 4 : Outro

## ATESTANTE
* Nome: Atestante
* Referência: ATESTANT.CNV
* Nota: variável disponível à partir de 2001 incluso
* Tipo: fator
* 0, 6, 7, 8, 9 : NA
* 1 : Sim
* 2 : Substituto
* 3 : IML
* 4 : SVO
* 5 : Outro

## CODESTAB
* Nome: Código do estabelecimento
* Tipo: string

## CB_PRE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CODBAIOCOR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ESCMAE2010
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUMERODV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUMSUS
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## STDOEPIDEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## STDONOVA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DIFDATA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTCONCASO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CODINST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Referência: CODINST.CNV
* Tipo: fator
* E : Estadual
* R : Regional
* M : Municipal

## DTATESTADO
* Nome: Data do atestado
* Tipo: date

## DTCADASTRO
* Nome: Data do cadastro
* Tipo: date

## DTINVESTIG
* Nome: Data da investigação
* Tipo: date

## DTRECEBIM
* Nome: Data do recebimento
* Tipo: date

## FONTEINV
* Nome: Fonte da investigação
* Referência: FONTEINV.CNV
* Tipo: fator
* 9 : NA
* 1 : Comitê de Mortalidade Materna e/ou Infantil
* 2 : Visita familiar / Entrevista família
* 3 : Estabelecimento de saúde / Prontuário
* 4 : Relacionamento com outros bancos de dados
* 5 : SVO
* 6 : IML
* 7 : Outra fonte
* 8 : Múltiplas fontes

## HORAOBITO
* Nome: Hora do óbito
* Tipo: date

## NUMERODN
* Nome: Número da declaração de nascimento
* Tipo: numeric

## TPASSINA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPPOS
* Nome: Investigação do óbito
* Referência: INVESTIG.CNV
* Tipo: fator
* S : Investigado
* N : Não investigado

## UFINFORM
* Nome: Unidade Federativa onde foi informado o óbito
* Referência: INVESTIG.CNV
* Tipo: fator
* 0, 99 : NA
* 11 : Rondônia
* 12 : Acre
* 13 : Amazonas
* 14 : Roraima
* 15 : Pará
* 16 : Amapá
* 17 : Tocantins
* 21 : Maranhão
* 22 : Piauí
* 23 : Ceará
* 24 : Rio Grande do Norte
* 25 : Paraíba
* 20, 26 : Pernambuco
* 27 : Alagoas
* 28 : Sergipe
* 29 : Bahia
* 31 : Minas Gerais
* 32 : Espírito Santo
* 33 : Rio de Janeiro
* 35 : São Paulo
* 41 : Paraná
* 42 : Santa Catarina
* 43 : Rio Grande do Sul
* 50 : Mato Grosso do Sul
* 51 : Mato Grosso
* 52 : Goiás
* 53 : Distrito Federal

## MORTEPARTO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPOBITOCOR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## DTCADINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ORIGEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CAUSAMAT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ATESTADO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CODIFICADO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CODMUNNATU
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CRM
* Nome: Número do CRM do médico responsável pela declaração de óbito
* Tipo: fator

## ESCFALAGR1
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ESCMAEAGR1
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## ESTABDESCR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## FONTES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## FONTESINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUDIASINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUDIASOBCO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## NUMEROLOTE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## STCODIFICA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPNIVELINV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPRESGINFO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## VERSAOSCB
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## VERSAOSIST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator