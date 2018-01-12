# Pré-processamento arquivos SINASC

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SINASC posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `NASCIDO.DEF`. Situações de exceção são explicadas quando necessário.

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## NUMERODN
* Nome: Número da Declaração de Nascimento (DN), sequencial pelo código da UF informante e por ano.
* Tipo: inteiro

## CODINST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ORIGEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## NUMERODV
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## PREFIXODN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODESTAB
* Nome: Código do estabelecimento de saúde.
* Tipo: texto

## CODMUNNASC
* Nome: Código do município de ocorrência.
* Tipo: inteiro

## LOCNASC
* Nome: Local de ocorrência do nascimento
* Tipo: fator
* 1 : Hospital
* 2 : Outro estabelecimento de saúde
* 3 : Domicílio
* 4 : Outros
* 0;5;6;7;8;9 : NA

## IDADEMAE
* Nome: Idade da mãe em anos.
* Tipo: inteiro
* 0;99 : NA

## ESTCIVMAE
* Nome: Estado civil
* Tipo: fator
* 1 : Solteira
* 2 : Casada
* 3 : Viúva
* 4 : Separada judicialmente
* 5 : União consensual
* 0;6;7;8;9 : NA

## ESCMAE
* Nome: Escolaridade, anos de estudo concluídos
* Tipo: fator
* 1 : Nenhum
* 2 : 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 anos ou mais
* 8 : 9 a 11 anos
* 6;7;9 : NA

## CODOCUPMAE
* Nome: Ocupação, conforme a Classificação Brasileira de Ocupações (CBO-2002)
* Tipo: texto

## QTDFILVIVO
* Nome: Número de filhos vivos
* Tipo: inteiro
* 99 : NA

## QTDFILMORT
* Nome: Número de filhos mortos
* Tipo: inteiro
* 99 : NA

## CODMUNRES
* Nome: Município de residência da mãe
* Tipo: inteiro

## GESTACAO
* Nome: Semanas de gestação
* Tipo: fator
* 1 : Menos de 22 semanas
* 2 : 22 a 27 semanas
* 3 : 28 a 31 semanas
* 4 : 32 a 36 semanas
* 5 : 37 a 41 semanas
* 6 : 42 semanas ou mais
* 0;7;8;9 : NA

## GRAVIDEZ
* Nome: Tipo de gravidez
* Tipo: fator
* 1 : Única
* 2: Dupla
* 3: Tripla e mais
* 0;4;5;6;7;8;9 : NA

## PARTO
* Nome: Tipo de parto
* Tipo: fator
* 1 : Vaginal
* 2 : Cesáreo
* 0;3;4;5;6;7;8;9 : NA

## CONSULTAS
* Nome: Número de consultas de pré-natal
* Tipo: fator
* 1 : Nenhuma
* 2 : 1 a 3 vezes
* 3 : 4 a 6 vezes
* 4 : 7 ou mais vezes
* 0;5;6;7;8;9 : NA

## DTNASC
* Nome: Data do nascimento
* Tipo: data

## HORANASC
* Nome: Hora do nascimento
* Tipo: texto

## SEXO
* Nome: Sexo
* Tipo: fator
* 1 : Masculino
* 2 : Feminino
* 0;9 : NA

## APGAR1
* Nome: APGAR no primeiro minuto
* Tipo: numérico
* 99 : NA

## APGAR5
* Nome: APGAR no quinto minuto
* Tipo: numérico
* 99 : NA

## RACACOR
* Nome: Raça/cor
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## PESO
* Nome: Peso ao nascer, em gramas
* Tipo: numérico

## IDANOMAL
* Nome: Anomalia congênita
* Tipo: fator
* 1 : Sim
* 2 : Não
* 3;4;5;6;7;8;9 : NA

## DTCADASTRO
* Nome: Data de cadastramento no sistema
* Tipo: data

## CODANOMAL
* Nome: Código de malformação congênita ou anomalia cromossômica, de acordo com a CID-10
* Tipo: texto

## NUMEROLOTE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## VERSAOSIST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTRECEBIM
* Nome: Data de recebimento no nível central, data da última atualização do registro
* Tipo: data

## DIFDATA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTRECORIG
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## NATURALMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODMUNNATU
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODUFNATU
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ESCMAE2010
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## SERIESCMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTNASCMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## RACACORMAE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## QTDGESTANT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## QTDPARTNOR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## QTDPARTCES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## IDADEPAI
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTULTMENST
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## SEMAGESTAC
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPMETESTIM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CONSPRENAT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## MESPRENAT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPAPRESENT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STTRABPART
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STCESPARTO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPNASCASSI
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPFUNCRESP
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPDOCRESP
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTDECLARAC
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ESCMAEAGR1
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPROBSON
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STDNEPIDEM
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STDNNOVA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODPAISRES
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## PARIDADE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro