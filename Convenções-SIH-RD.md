# Pré-processamento arquivos SIH-RD

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIH-RD posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `SP2008.DEF`. Situações de exceção são explicadas quando necessário.

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## UF_ZI
* Nome: Município de residência
* Tipo: texto

## ANO_CMPT
* Nome: Ano de processamento da AIH, formato aaaa
* Tipo: inteiro

## MES_CMPT
* Nome: Mês de processamento da AIH, formato mm
* Tipo: inteiro

## ESPEC
* Nome: Especialidade do leito
* Tipo: fator
* 1 : Cirurgia
* 2 : Obstetrícia
* 3 : Clínica médica
* 4 : Crônicos
* 5 : Psiquiatria
* 6 : Pneumologia sanitária
* 7 : Pediatria
* 8 : Reabilitação
* 9 : Hospital dia (cirúrgicos)
* 10 : Hospital dia (AIDS)
* 11 : Hospital dia (fibrose cística)
* 12 : Hospital dia (intercorrência pós transplantes)
* 13 : Hospital dia (geriatria)
* 14 : Hospital dia (saúde mental)

## CGC_HOSP
* Nome: CNPJ do estabelecimento
* Tipo: texto


## N_AIH
* Nome: Número da AIH
* Tipo: texto

## IDENT
* Nome: Identificação do tipo da AIH
* Tipo: fator
* 1 : Principal
* 3 : Continuação
* 5 : Longa permanência

## CEP
* Nome: CEP do paciente
* Tipo: texto

## MUNIC_RES
* Nome: Município de residência do paciente
* Tipo: inteiro

## NASC
* Nome: Data de nascimento do paciente
* Tipo: data

## SEXO
* Nome: Sexo do paciente
* Tipo: fator
* 1 : Masculino
* 2 : Feminino
* 3 : Feminino
* 0;9 : Ignorado

## UTI_MES_IN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_AN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_AL
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_TO
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## MARCA_UTI
* Nome: Indica qual o tipo de UTI utilizada pelo paciente
* Tipo: fator
* 0 : Não utilizou UTI
* 74 : UTI adulto - tipo I
* 75 : UTI adulto - tipo II
* 76 : UTI adulto - tipo III
* 77 : UTI infantil - tipo I
* 78 : UTI infantil - tipo II
* 79 : UTI infantil - tipo III
* 80 : UTI neonatal - tipo I
* 81 : UTI neonatal - tipo II
* 82 : UTI neonatal - tipo III
* 83 : UTI de queimados
* 85 : UTI coronariana tipo II - UCO tipo II
* 86 : UTI coronariana tipo III - UCO tipo III
* 99 : UTI Doador
* 1 : Utilizou mais de um tipo de UTI

## UTI_INT_IN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_AN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_AL
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_TO
* Nome: Quantidade de diárias em unidade intermediária
* Tipo: inteiro

## DIAR_ACOM
* Nome: Quantidade de diárias de acompanhante
* Tipo: inteiro

## QT_DIARIAS
* Nome: Quantidade de diárias
* Tipo: inteiro

## PROC_SOLIC
* Nome: Procedimento solicitado
* Tipo: texto

## PROC_REA
* Nome: Procedimento realizado
* Tipo: texto

## VAL_SH
* Nome: Valor de serviços hospitalares
* Tipo: numérico

## VAL_SP
* Nome: Valor de serviços profissionais
* Tipo: numérico

## VAL_SADT
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_RN
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_ACOMP
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_ORTP
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_SANGUE
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_SADTSR
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_TRANSP
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_OBSANG
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_PED1AC
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_TOT
* Nome: Valor total da AIH
* Tipo: numérico

## VAL_UTI
* Nome: Valor de UTI
* Tipo: numérico

## US_TOT
* Nome: Valor total, em dólar
* Tipo: numérico

## DT_INTER
* Nome: Data de internação, no formato aaaammdd
* Tipo: data

## DT_SAIDA
* Nome: Data de saíde, no formato aaaammdd
* Tipo: data

## DIAG_PRINC
* Nome: Código de diagnóstico principal (CID10)
* Tipo: texto

## DIAG_SECUN
* Nome: Código de diagnóstico secundário (CID10)
* Nota: Preenchido com zeros a partir de janeiro de 2015
* Tipo: texto

## COBRANCA
* Nome: Motivo de saída/permanência
* Tipo: fator
* 11 : Alta curado
* 12 : Alta melhorado
* 14 : Alta a pedido
* 15 : Alta com previsão de retorno p/acomp do paciente
* 16 : Alta por evasão
* 18 : Alta por outros motivos
* 19 : Alta de paciente agudo em psiquiatria
* 21 : Permanência por características próprias da doença
* 22 : Permanência por intercorrência
* 23 : Permanência por impossibilidade sócio-familiar
* 24 : Permanência proc doação órg, tec, cél-doador vivo
* 25 : Permanência proc doação órg, tec, cél-doador morto
* 26 : Permanência por mudança de procedimento
* 27 : Permanência por reoperação
* 28 : Permanência por outros motivos
* 29 : Transferência para internação domiciliar
* 32 : Transferência para internação domiciliar
* 31 : Transferência para outro estabelecimento
* 41 : Óbito com DO fornecida pelo médico assistente
* 42 : Óbito com DO fornecida pelo IML
* 43 : Óbito com DO fornecida pelo SVO
* 51 : Encerramento administrativo
* 61 : Alta da mãe/puérpera e do recém-nascido
* 17 : Alta da mãe/puérpera e do recém-nascido
* 62 : Alta da mãe/puérpera e permanência recém-nascido
* 13 : Alta da mãe/puérpera e permanência recém-nascido
* 63 : Alta da mãe/puérpera e óbito do recém-nascido
* 64 : Alta da mãe/puérpera com óbito fetal
* 65 : Óbito da gestante e do concepto
* 66 : Óbito da mãe/puérpera e alta do recém-nascido
* 67 : Óbito da mãe/puérpera e permanência recém-nascido

## NAT_JUR
* Nome: Natureza jurídica do estabelecimento, conforme a Comissão Nacional de Classificação - CONCLA
* Tipo: fator
* 1015 : Órgão Público do Poder Executivo Federal
* 1023 : Órgão Público do Poder Exec Estadual ou Distr Fed
* 1031 : Órgão Público do Poder Executivo Municipal
* 1040 : Órgão Público do Poder Legislativo Federal
* 1058 : Órgão Público do Poder Legisl Estadual ou Dist Fed
* 1066 : Órgão Público do Poder Legislativo Municipal
* 1074 : Órgão Público do Poder Judiciário Federal
* 1082 : Órgão Público do Poder Judiciário Estadual
* 1104 : Autarquia Federal
* 1112 : Autarquia Estadual ou do Distrito Federal
* 1120 : Autarquia Municipal
* 1139 : Fundação Federal
* 1147 : Fundação Estadual ou do Distrito Federal
* 1155 : Fundação Municipal
* 1163 : Órgão Público Autônomo Federal
* 1171 : Órgão Público Autônomo Estadual ou Distr Federal
* 1180 : Órgão Público Autônomo Estadual ou Distr Federal
* 1198 : Comissão Polinacional
* 1201 : Fundo Público
* 1210 : Associação Pública
* 2011 : Empresa Pública
* 2038 : Sociedade de Economia Mista
* 2046 : Sociedade Anônima Aberta
* 2054 : Sociedade Anônima Fechada
* 2062 : Sociedade Empresária Limitada
* 2070 : Sociedade Empresária em Nome Coletivo
* 2089 : Sociedade Empresária em Comandita Simples
* 2097 : Sociedade Empresária em Comandita por Ações
* 2127 : Sociedade em Conta de Participação
* 2135 : Empresário (Individual)
* 2143 : Cooperativa
* 2151 : Consórcio de Sociedades
* 2160 : Grupo de Sociedades
* 2178 : Estabelecimento no Brasil de Sociedade Estrangeira
* 2194 : Estab no Brasil Empr Binacional Argentina-Brasil
* 2216 : Empresa Domiciliada no Exterior
* 2224 : Clube/Fundo de Investimento
* 2232 : Sociedade Simples Pura
* 2240 : Sociedade Simples Limitada
* 2259 : Sociedade Simples em Nome Coletivo
* 2267 : Sociedade Simples em Comandita Simples
* 2275 : Empresa Binacional
* 2283 : Consórcio de Empregadores
* 2291 : Consórcio Simples
* 2305 : Empr Individ Responsab Limitada (Natur Empresária)
* 2313 : Empr Individ Responsab Limitada (Natureza Simples)
* 3034 : Serviço Notarial e Registral (Cartório)
* 3069 : Fundação Privada
* 3077 : Serviço Social Autônomo
* 3085 : Condomínio Edilício
* 3107 : Comissão de Conciliação Prévia
* 3115 : Entidade de Mediação e Arbitragem
* 3123 : Partido Político
* 3131 : Entidade Sindical
* 3204 : Estab no Brasil de Fundação ou Associação Estrang
* 3212 : Fundação ou Associação Domiciliada no Exterior
* 3220 : Organização Religiosa
* 3239 : Comunidade Indígena
* 3247 : Fundo Privado
* 3999 : Associação Privada
* 4014 : Empresa Individual Imobiliária
* 4022 : Segurado Especial
* 4081 : Contribuinte Individual
* 4090 : Candidato a Cargo Político Eletivo
* 4111 : Leiloeiro
* 5010 : Organização Internacional
* 5029 : Representação Diplomática Estrangeira
* 5037 : Outras Instituições Extraterritoriais
* 0 : Ignorado

## GESTAO
* Nome: Indica o tipo de gestão do hospital
* Tipo: fator
* 0 : Estadual
* 2 : Estadual plena
* 1 : Municipal planea assist
* 3 : Ignorado
* 4 : Ignorado

## RUBRICA
* Nome: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## IND_VDRL
* Nome: Indica exame VDRL
* Tipo: fator
* 0 : Não
* 1 : Sim

## MUNIC_MOV
* Nome: Município do estabelecimento
* Tipo: inteiro

## COD_IDADE
* Nome: Unidade de medida da idade
* Tipo: fator
* 0 : Ignorado
* 2 : Dias
* 3 : Meses
* 4 : Anos

## IDADE
* Nome: Idade
* Tipo: inteiro

## DIAS_PERM
* Nome: Dias de permanência
* Tipo: inteiro