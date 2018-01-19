# Pré-processamento arquivos SIM

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIM posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `OBITO.DEF`. Situações de exceção são explicadas quando necessário.

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## NUMERODO
* Nome: Número da DO, sequencial por UF e por ano.
* Tipo: texto

## CODINST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator
* E : Estadual
* R : Regional
* M : Municipal

## NUMERODV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## ORIGEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## TIPOBITO
* Nome: Tipo do óbito
* Tipo: fator
* 1 : Fetal
* 2 : Não Fetal
* 0;9 : NA

## DTOBITO
* Nome: Data do óbito
* Tipo: data

## HORAOBITO
* Nome: hora do falecimento
* Tipo: texto

## NUMSUS
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## NATURAL
* Nome: Naturalidade, conforme a tabela de países. Se for brasileiro, porém, o primeiro digito contêm 8 e os demais caracteres correspondem a UF de naturalidade.
* Tipo: fator
* Nota: Preenchida conforme tabela constante no arquivo `NATURAL.CNV`.

## CODMUNNATU
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTNASC
* Nome: data de nascimento do falecido
* Tipo: data

## IDADE
* Nome: idade (codificada)
* Tipo: texto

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
* Tipo: fator
* 1 : Masculino
* 2 : Feminino
* 0;9 : NA

## RACACOR
* Nome: Raça ou cor
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena
* 0;6;7;8;9 : NA

## ESTCIV
* Nome: Estado civil
* Tipo: fator
* 1 : Solteiro
* 2 : Casado
* 3 : Viúvo
* 4 : Separado judicialmente
* 5 : União consensual
* 0;6;7;8;9 : NA

## ESC
* Nome: Escolaridade
* Tipo: fator
* 1 : Nenhuma
* 2: 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 e mais
* 8 : De 9 a 11 anos
* 0;6;7;9;A : NA

## ESC2010
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## SERIESCFAL
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## OCUP
* Nome: Ocupação
* Tipo: fator
* Nota: Para óbitos até 2005 incluso, segue-se a tabela `OCUPA.CNV`. Para óbitos à partir de 2006, segue-se a tabela `CBO2002.CNV`.
* Nota: A tabela de referência `OCUPA.CNV` utilizada pelo DataSUS contém o mesmo código empregado para mais de uma ocupação. Por exemplo, o código "00200" refere-se às ocupações "APLICADOR SEM ESPECIFICACAO", "AUTONOMO", "CLASSIFICADOR SEM ESPECIFICACAO" entre outras, de modo simultâneo. Optou-se por realizar a junção do banco de acordo com o primeiro registro encontrado na tabela de referência. Este caso aplica-se apenas para óbitos até 2005 incluso.

## CODMUNRES
* Nome: Município de residência do falecido
* Tipo: texto

## CODBAIRES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.

## CODMUNRES
* Nome: Código do município de residência
* Tipo: numérico
* Nota: código de 6 caracteres (sem dígito verificador)

## LOCOCOR
* Nome: Local de ocorrência do óbito
* Tipo: fator
* 1 : Hospital
* 2 : Outro estabelecimento de saúde
* 3 : Domicílio
* 4 : Via pública
* 5 : Outros
* 9 : NA

## CODESTAB
* Nome: Código do estabelecimento
* Tipo: texto

## ESTABDESCR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## CODMUNOCOR
* Nome: Código do município de ocorrência do óbito
* Tipo: texto

## IDADEMAE
* Nome: Idade da mãe
* Tipo: numérica
* 0 : NA

## ESCMAE
* Nome: Escolaridade da mãe
* Tipo: fator
* 1 : Nenhuma
* 2 : 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 e mais
* 8 : De 9 a 11 anos
* 0;6;7;9;A : NA

## ESCMAE2010
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## SERIESCMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## OCUPMAE
* Nome: Ocupação da mãe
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
* Tipo: fator
* 1 : Única
* 2 : Dupla
* 3 : Tríplice e mais
* 9 : NA

## SEMAGESTAC
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## GESTACAO
* Nome: Gestação
* Tipo: fator
* A : 21 a 27 semanas
* 1 : Menos de 22 semanas
* 2 : 22 a 27 semanas
* 3 : 28 a 31 semanas
* 4 : 32 a 36 semanas
* 5 : 37 a 41 semanas
* 6 : 42 semanas e mais
* 7 : 28 semanas e mais
* 8 : 28 a 36 semanas
* 0;9 : NA

## PARTO
* Nome: Parto
* Tipo: fator
* 1 : Vaginal
* 2 : Cesáreo
* 0;3;4;5;6;7;8;9 : NA

## OBITOPARTO
* Nome: Óbito no parto
* Tipo: fator
* Nota: Os códigos 0, 5, 6, 7, 8 e 9 são atribuidos como "Erro" no arquivo `OBITOPARTO.CNV`, Optou-se por considerá-los como NA.
* 1 : Antes
* 2 : Durante
* 3 : Depois
* 0;4;5;6;7;8;9 : NA

## PESO
* Nome: Peso
* Tipo: numérica
* 0 : NA

## NUMERODN
* Nome: Número da declaração de nascimento
* Tipo: texto

## TPMORTEOCO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## OBITOGRAV
* Nome: Óbito na gravidez
* Tipo: fator
* 1 : Sim
* 2 : Não
* 3;4;5;6;7;8;9 : NA

## OBITOPUERP
* Nome: Óbito no puerpério
* Tipo: fator
* 1 : De 0 a 42 dias
* 2 : De 43 dias a 1 ano
* 3 : Não
* 4;5;6;7;8;9 : NA

## ASSISTMED
* Nome: Assistência médica
* Tipo: fator
* 1 : Sim
* 2 : Não
* 9 : NA

## EXAME
* Nome: Exame
* Tipo: fator
* 1 : Sim
* 2 : Não
* 9 : NA

## CIRURGIA
* Nome: Cirurgia
* Tipo: fator
* 1 : Sim
* 2 : Não
* 9 : NA

## NECROPSIA
* Nome: Necropsia
* 9 : NA
* 1 : Sim
* 2 : Não

## LINHAA
* Nome: Linha A do atestado de óbito
* Tipo: texto

## LINHAB
* Nome: Linha A do atestado de óbito
* Tipo: texto

## LINHAC
* Nome: Linha A do atestado de óbito
* Tipo: texto

## LINHAD
* Nome: Linha A do atestado de óbito
* Tipo: texto

## LINHAII
* Nome: Linha II do atestado de óbito
* Tipo: texto

## CAUSABAS
* Nome: Causa básica do óbito
* Tipo: texto
* Nota: Código CID-10

## CB_PRE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## CRM
* Nome: Número do CRM do médico responsável pela declaração de óbito
* Tipo: fator

## COMUNSVOIM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTATESTADO
* Nome: Data do atestado
* Tipo: date

## CIRCOBITO
* Nome: Circunstância do óbito
* Tipo: fator
* 1 : Acidente
* 2 : Suicídio
* 3 : Homicídio
* 4 : Outro
* 0;5;6;7;8;9 : NA

## ACIDTRAB
* Nome: Acidente de trabalho
* Tipo: fator
* 1 : Sim
* 2 : Não
* 9 : NA

## FONTE
* Nome: Fonte da informação
* Tipo: fator
* 1 : Boletim de Ocorrência
* 2 : Hospital
* 3 : Família
* 4 : Outro
* 9 : NA

## NUMEROLOTE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator

## TPPOS
* Nome: Investigação do óbito
* Tipo: fator
* S : Investigado
* N : Não investigado

## DTINVESTIG
* Nome: Data da investigação
* Tipo: date

## CAUSABAS_O
* Nome: Causa básica do óbito
* Tipo: texto
* Nota: Código CID-10

## DTCADASTRO
* Nome: Data do cadastro
* Tipo: date

## ATESTANTE
* Nome: Atestante
* Nota: variável disponível à partir de 2001 incluso
* Tipo: fator
* 1 : Sim
* 2 : Substituto
* 3 : IML
* 4 : SVO
* 5 : Outro
* 0;6;7;8;9 : NA

## STCODIFICA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## CODIFICADO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## VERSAOSIST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## VERSAOSCB
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## FONTEINV
* Nome: Fonte da investigação
* Tipo: fator
* 1 : Comitê de Mortalidade Materna e/ou Infantil
* 2 : Visita familiar / Entrevista família
* 3 : Estabelecimento de saúde / Prontuário
* 4 : Relacionamento com outros bancos de dados
* 5 : SVO
* 6 : IML
* 7 : Outra fonte
* 8 : Múltiplas fontes
* 9 : NA

## DTRECEBIM
* Nome: Data do recebimento
* Tipo: date

## ATESTADO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTRECORIGA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## CAUSAMAT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## ESCMAEAGR1
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## ESCFALAGR1
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## STDOEPIDEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## STDONOVA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DIFDATA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## NUDIASOBCO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## NUDIASOBIN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTCADINV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## TPOBITOCOR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTCONINV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## FONTES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## TPRESGINFO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## TPNIVELINV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## NUDIASINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTCADINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## MORTEPARTO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTCONCASO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## FONTESINF
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## ALTCAUSA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator