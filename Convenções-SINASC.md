# Pré-processamento arquivos SINASC

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SINASC posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `NASCIDO.DEF`. Situações de exceção são explicadas quando necessário.

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## NUMERODN
* Descrição: Número da Declaração de Nascimento (DN), sequencial pelo código da UF informante e por ano.
* Tipo: inteiro

## CODINST
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ORIGEM
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## NUMERODV
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## PREFIXODN
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODESTAB
* Descrição: Código do estabelecimento de saúde.
* Tipo: texto

## CODMUNNASC
* Descrição: Código do município de ocorrência.
* Tipo: inteiro

## LOCNASC
* Descrição: Local de ocorrência do nascimento
* Tipo: fator
* 1 : Hospital
* 2 : Outro estabelecimento de saúde
* 3 : Domicílio
* 4 : Outros
* 0;5;6;7;8;9 : NA

## IDADEMAE
* Descrição: Idade da mãe em anos.
* Tipo: inteiro
* 0;99 : NA

## ESTCIVMAE
* Descrição: Estado civil
* Tipo: fator
* 1 : Solteira
* 2 : Casada
* 3 : Viúva
* 4 : Separada judicialmente
* 5 : União consensual
* 0;6;7;8;9 : NA

## ESCMAE
* Descrição: Escolaridade, anos de estudo concluídos
* Tipo: fator
* 1 : Nenhum
* 2 : 1 a 3 anos
* 3 : 4 a 7 anos
* 4 : 8 a 11 anos
* 5 : 12 anos ou mais
* 8 : 9 a 11 anos
* 6;7;9 : NA

## CODOCUPMAE
* Descrição: Ocupação, conforme a Classificação Brasileira de Ocupações (CBO-2002)
* Tipo: texto

## QTDFILVIVO
* Descrição: Número de filhos vivos
* Tipo: inteiro
* 99 : NA

## QTDFILMORT
* Descrição: Número de filhos mortos
* Tipo: inteiro
* 99 : NA

## CODMUNRES
* Descrição: Município de residência da mãe
* Tipo: inteiro

## GESTACAO
* Descrição: Semanas de gestação
* Tipo: fator
* 1 : Menos de 22 semanas
* 2 : 22 a 27 semanas
* 3 : 28 a 31 semanas
* 4 : 32 a 36 semanas
* 5 : 37 a 41 semanas
* 6 : 42 semanas ou mais
* 0;7;8;9 : NA

## GRAVIDEZ
* Descrição: Tipo de gravidez
* Tipo: fator
* 1 : Única
* 2: Dupla
* 3: Tripla e mais
* 0;4;5;6;7;8;9 : NA

## PARTO
* Descrição: Tipo de parto
* Tipo: fator
* 1 : Vaginal
* 2 : Cesáreo
* 0;3;4;5;6;7;8;9 : NA

## CONSULTAS
* Descrição: Número de consultas de pré-natal
* Tipo: fator
* 1 : Nenhuma
* 2 : 1 a 3 vezes
* 3 : 4 a 6 vezes
* 4 : 7 ou mais vezes
* 0;5;6;7;8;9 : NA

## DTNASC
* Descrição: Data do nascimento
* Tipo: data

## HORANASC
* Descrição: Hora do nascimento
* Tipo: texto

## SEXO
* Descrição: Sexo
* Tipo: fator
* 1 : Masculino
* 2 : Feminino
* 0;9 : NA

## APGAR1
* Descrição: APGAR no primeiro minuto
* Tipo: numérico
* 99 : NA

## APGAR5
* Descrição: APGAR no quinto minuto
* Tipo: numérico
* 99 : NA

## RACACOR
* Descrição: Raça/cor
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## PESO
* Descrição: Peso ao nascer, em gramas
* Tipo: numérico

## IDANOMAL
* Descrição: Anomalia congênita
* Tipo: fator
* 1 : Sim
* 2 : Não
* 3;4;5;6;7;8;9 : NA

## DTCADASTRO
* Descrição: Data de cadastramento no sistema
* Tipo: data

## CODANOMAL
* Descrição: Código de malformação congênita ou anomalia cromossômica, de acordo com a CID-10
* Tipo: texto

## NUMEROLOTE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## VERSAOSIST
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: texto

## DTRECEBIM
* Descrição: Data de recebimento no nível central, data da última atualização do registro
* Tipo: data

## DIFDATA
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTRECORIG
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## NATURALMAE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODMUNNATU
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODUFNATU
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ESCMAE2010
* Descrição: Escolaridade da mãe classificada a partir de 2010
* Tipo: fator
* 0: Sem escolaridade
* 1: Fundamental 1 (1ª a 4ª série)
* 2: FUndamental 2 (5ª a 8ª série)
* 3: Médio (antigo 2º grau)
* 4: Superior Incompleto
* 5: Superior completo
* 9: Ignorado
* Nota: Conferido pela SEMUS de Vitória-ES

## SERIESCMAE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTNASCMAE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## RACACORMAE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Amarela
* 4 : Parda
* 5 : Indígena

## QTDGESTANT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## QTDPARTNOR
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## QTDPARTCES
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## IDADEPAI
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTULTMENST
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: data

## SEMAGESTAC
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPMETESTIM
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CONSPRENAT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## MESPRENAT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPAPRESENT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STTRABPART
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STCESPARTO
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPNASCASSI
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPFUNCRESP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPDOCRESP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## DTDECLARAC
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## ESCMAEAGR1
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## TPROBSON
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STDNEPIDEM
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## STDNNOVA
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## CODPAISRES
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## PARIDADE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro