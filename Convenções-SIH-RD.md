# Pré-processamento arquivos SIH-RD

Seguem abaixo os procedimentos de pré-processamento realizados pelo pacote para arquivos SIH-RD posteriores a 1996 para cada variável do banco. Arquivos anteriores a 1996 não são suportados nesta versão.

Os procedimentos seguem os arquivos de definição CNV disponibilizados pelo DataSUS, conforme referenciados pelo arquivo `SP2008.DEF`. Situações de exceção são explicadas quando necessário.

**Como padrão, todos os campos preenchidos como "Não informado" ou "Ignorado" são tratados como NA.**

## UF_ZI
* Descrição: Município de residência
* Tipo: texto

## ANO_CMPT
* Descrição: Ano de processamento da AIH, formato aaaa
* Tipo: inteiro

## MES_CMPT
* Descrição: Mês de processamento da AIH, formato mm
* Tipo: inteiro

## ESPEC
* Descrição: Especialidade do leito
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
* Descrição: CNPJ do estabelecimento
* Tipo: texto


## N_AIH
* Descrição: Número da AIH
* Tipo: texto

## IDENT
* Descrição: Identificação do tipo da AIH
* Tipo: fator
* 1 : Principal
* 3 : Continuação
* 5 : Longa permanência

## CEP
* Descrição: CEP do paciente
* Tipo: texto

## MUNIC_RES
* Descrição: Município de residência do paciente
* Tipo: inteiro

## NASC
* Descrição: Data de nascimento do paciente
* Tipo: data

## SEXO
* Descrição: Sexo do paciente
* Tipo: fator
* 1 : Masculino
* 2 : Feminino
* 3 : Feminino
* 0;9 : NA

## UTI_MES_IN
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_AN
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_AL
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_MES_TO
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## MARCA_UTI
* Descrição: Indica qual o tipo de UTI utilizada pelo paciente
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
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_AN
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_AL
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: inteiro

## UTI_INT_TO
* Descrição: Quantidade de diárias em unidade intermediária
* Tipo: inteiro

## DIAR_ACOM
* Descrição: Quantidade de diárias de acompanhante
* Tipo: inteiro

## QT_DIARIAS
* Descrição: Quantidade de diárias
* Tipo: inteiro

## PROC_SOLIC
* Descrição: Procedimento solicitado
* Tipo: texto

## PROC_REA
* Descrição: Procedimento realizado
* Tipo: texto

## VAL_SH
* Descrição: Valor de serviços hospitalares
* Tipo: numérico

## VAL_SP
* Descrição: Valor de serviços profissionais
* Tipo: numérico

## VAL_SADT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_RN
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_ACOMP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_ORTP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_SANGUE
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_SADTSR
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_TRANSP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_OBSANG
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_PED1AC
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## VAL_TOT
* Descrição: Valor total da AIH
* Tipo: numérico

## VAL_UTI
* Descrição: Valor de UTI
* Tipo: numérico

## US_TOT
* Descrição: Valor total, em dólar
* Tipo: numérico

## DT_INTER
* Descrição: Data de internação, no formato aaaammdd
* Tipo: data

## DT_SAIDA
* Descrição: Data de saíde, no formato aaaammdd
* Tipo: data

## DIAG_PRINC
* Descrição: Código de diagnóstico principal (CID10)
* Tipo: texto

## DIAG_SECUN
* Descrição: Código de diagnóstico secundário (CID10)
* Nota: Preenchido com zeros a partir de janeiro de 2015
* Tipo: texto

## COBRANCA
* Descrição: Motivo de saída/permanência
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
* Descrição: Natureza jurídica do estabelecimento, conforme a Comissão Nacional de Classificação - CONCLA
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
* 0 : NA

## GESTAO
* Descrição: Indica o tipo de gestão do hospital
* Tipo: fator
* 0 : Estadual
* 2 : Estadual plena
* 1 : Municipal planea assist
* 3;4 : NA

## RUBRICA
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## IND_VDRL
* Descrição: Indica exame VDRL
* Tipo: fator
* 0 : Não
* 1 : Sim

## MUNIC_MOV
* Descrição: Município do estabelecimento
* Tipo: inteiro

## COD_IDADE
* Descrição: Unidade de medida da idade
* Tipo: fator
* 2 : Dias
* 3 : Meses
* 4 : Anos
* 0 : NA

## IDADE
* Descrição: Idade
* Tipo: inteiro

## DIAS_PERM
* Descrição: Dias de permanência
* Tipo: inteiro

## MORTE
* Descrição: Indica óbito
* Tipo: fator
* 0 : Não
* 1 : Sim

## NACIONAL
* Descrição: Nacionalidade do paciente
* Tipo: fator
* 170 : Abissinia
* 171 : Acores
* 172 : Afar frances
* 241 : Afeganistao
* 93 : Albania
* 30 : Alemanha
* 174 : Alto volta
* 94 : Andorra
* 175 : Angola
* 334 : Antartica francesa
* 337 : Antartico argentino
* 333 : Antartico britanico, territorio
* 336 : Antartico chileno
* 338 : Antartico noruegues
* 28 : Antigua e. dep. barbuda
* 29 : Antilhas holandesas
* 339 : Apatrida
* 242 : Arabia saudita
* 176 : Argelia
* 21 : Argentina
* 347 : Armenia
* 289 : Arquipelago de bismark
* 175 : Angola
* 285 : Arquipelago manahiki
* 286 : Arquipelago midway
* 33 : Aruba
* 175 : Angola
* 198 : Ascensao e tristao da cunha,is
* 287 : Ashmore e cartier
* 288 : Australia
* 95 : Austria
* 138 : Azerbaijao
* 243 : Bahrein
* 342 : Bangladesh
* 44 : Barbados
* 139 : Bashkista
* 177 : Bechuanalandia
* 31 : Belgica
* 46 : Belize
* 178 : Benin
* 83 : Bermudas
* 246 : Bhutan
* 244 : Birmania
* 22 : Bolivia
* 134 : Bosnia herzegovina
* 179 : Botsuana
* 10 : Brasil
* 245 : Brunei
* 96 : Bulgaria
* 238 : Burkina fasso
* 180 : Burundi
* 141 : Buryat
* 343 : Cabo verde
* 181 : Camaroes
* 34 : Canada
* 142 : Carelia
* 247 : Catar
* 143 : Cazaquistao
* 248 : Ceilao
* 182 : Ceuta e melilla
* 183 : Chade
* 144 : Chechen ingusth
* 23 : Chile
* 42 : China
* 249 : China (taiwan)
* 97 : Chipre
* 145 : Chuvash
* 275 : Cingapura
* 26 : Colombia
* 40 : Comunidade das bahamas
* 54 : Comunidade dominicana
* 185 : Congo
* 43 : Coreia
* 186 : Costa do marfim
* 51 : Costa rica
* 250 : Coveite
* 130 : Croacia
* 52 : Cuba
* 53 : Curacao
* 146 : Dagesta
* 187 : Daome
* 340 : Dependencia de ross
* 98 : Dinamarca
* 188 : Djibuti
* 99 : Eire
* 251 : Emirados arabes unidos
* 27 : Equador
* 100 : Escocia
* 136 : Eslovaquia
* 132 : Eslovenia
* 35 : Espanha
* 129 : Estado da cidade do vaticano
* 57 : Estados assoc. das antilhas
* 36 : Estados unidos da america (eua)
* 147 : Estonia
* 190 : Etiopia
* 252 : Filipinas
* 102 : Finlandia
* 37 : Franca
* 192 : Gambia
* 193 : Gana
* 194 : Gaza
* 148 : Georgia
* 103 : Gibraltar
* 149 : Gorno altai
* 32 : Gra-bretanha
* 59 : Granada
* 104 : Grecia
* 84 : Groenlandia
* 292 : Guam
* 61 : Guatemala
* 87 : Guiana francesa
* 195 : Guine
* 344 : Guine bissau
* 196 : Guine equatorial
* 105 : Holanda
* 64 : Honduras
* 63 : Honduras britanicas
* 253 : Hong-kong
* 106 : Hungria
* 254 : Iemen
* 345 : Iemen do sul
* 197 : Ifni
* 300 : Ilha johnston e sand
* 69 : Ilha milhos
* 293 : Ilhas baker
* 107 : Ilhas baleares
* 199 : Ilhas canarias
* 294 : Ilhas cantao e enderburg
* 295 : Ilhas carolinas
* 297 : Ilhas christmas
* 184 : Ilhas comores
* 290 : Ilhas cook
* 108 : Ilhas cosmoledo (lomores)
* 117 : Ilhas de man
* 109 : Ilhas do canal
* 296 : Ilhas do pacifico
* 58 : Ilhas falklands
* 101 : Ilhas faroes
* 298 : Ilhas gilbert
* 60 : Ilhas guadalupe
* 299 : Ilhas howland e jarvis
* 301 : Ilhas kingman reef
* 305 : Ilhas macdonal e heard
* 302 : Ilhas macquaire
* 67 : Ilhas malvinas
* 303 : Ilhas marianas
* 304 : Ilhas marshall
* 306 : Ilhas niue
* 307 : Ilhas norfolk
* 315 : Ilhas nova caledonia
* 318 : Ilhas novas hebridas
* 308 : Ilhas palau
* 320 : Ilhas pascoa
* 321 : Ilhas pitcairin
* 309 : Ilhas salomao
* 326 : Ilhas santa cruz
* 65 : Ilhas serranas
* 310 : Ilhas tokelau
* 80 : Ilhas turca
* 47 : Ilhas turks e caicos
* 82 : Ilhas virgens americanas
* 81 : Ilhas virgens britanicas
* 311 : Ilhas wake
* 332 : Ilhas wallis e futuna
* 255 : India
* 256 : Indonesia
* 110 : Inglaterra
* 257 : Ira
* 258 : Iraque
* 112 : Irlanda
* 111 : Irlanda do norte
* 113 : Islandia
* 259 : Israel
* 39 : Italia
* 114 : Iugoslavia
* 66 : Jamaica
* 41 : Japao
* 260 : Jordania
* 150 : Kabardino balkar
* 312 : Kalimatan
* 151 : Kalmir
* 346 : Kara kalpak
* 152 : Karachaevocherkess
* 153 : Khakass
* 261 : Kmer/camboja
* 154 : Komi
* 262 : Kuwait
* 263 : Laos
* 200 : Lesoto
* 155 : Letonia
* 264 : Libano
* 201 : Liberia
* 202 : Libia
* 115 : Liechtenstein
* 156 : Lituania
* 116 : Luxemburgo
* 265 : Macau
* 205 : Madagascar
* 203 : Madeira
* 266 : Malasia
* 204 : Malawi
* 267 : Maldivas,is
* 206 : Mali
* 157 : Mari
* 207 : Marrocos
* 68 : Martinica
* 268 : Mascate
* 208 : Mauricio
* 209 : Mauritania
* 85 : Mexico
* 284 : Mianma
* 210 : Mocambique
* 158 : Moldavia
* 118 : Monaco
* 269 : Mongolia
* 70 : Monte serrat
* 137 : Montenegro
* 240 : Namibia
* 314 : Nauru
* 270 : Nepal
* 211 : Nguane
* 71 : Nicaragua
* 213 : Nigeria
* 119 : Noruega
* 316 : Nova guine
* 317 : Nova zelandia
* 271 : Oman
* 159 : Ossetia setentrional
* 121 : Pais de gales
* 122 : Paises baixos
* 272 : Palestina
* 72 : Panama
* 73 : Panama(zona do canal)
* 214 : Papua nova guine
* 273 : Paquistao
* 24 : Paraguai
* 89 : Peru
* 322 : Polinesia francesa
* 123 : Polonia
* 74 : Porto rico
* 45 : Portugal
* 215 : Pracas norte africanas
* 216 : Protetor do sudoeste africano
* 217 : Quenia
* 160 : Quirguistao
* 75 : Quitasueno
* 189 : Republica arabe do egito
* 218 : Republica centro africana
* 173 : Republica da africa do sul
* 140 : Republica da bielorrussia
* 133 : Republica da macedonia
* 56 : Republica de el salvador
* 291 : Republica de fiji
* 120 : Republica de malta
* 191 : Republica do gabao
* 62 : Republica do haiti
* 212 : Republica do niger
* 55 : Republica dominicana
* 88 : Republica guiana
* 135 : Republica tcheca
* 20 : Reservado
* 48 : Reservado
* 49 : Reservado
* 50 : Reservado
* 219 : Reuniao
* 220 : Rodesia (zimbabwe)
* 124 : Romenia
* 76 : Roncador
* 221 : Ruanda
* 274 : Ruiquiu,is
* 348 : Russia
* 222 : Saara espanhol
* 323 : Sabah
* 324 : Samoa americana
* 325 : Samoa ocidental
* 125 : San marino
* 223 : Santa helena
* 77 : Santa lucia
* 78 : Sao cristovao
* 224 : Sao tome e principe
* 79 : Sao vicente
* 327 : Sarawak
* 349 : Senegal
* 276 : Sequin
* 226 : Serra leoa
* 131 : Servia
* 225 : Seychelles
* 277 : Siria
* 227 : Somalia, republica
* 278 : Sri-lanka
* 86 : St. pierre et miquelon
* 228 : Suazilandia
* 229 : Sudao
* 126 : Suecia
* 38 : Suica
* 90 : Suriname
* 127 : Svalbard e jan mayer,is
* 161 : Tadjiquistao
* 279 : Tailandia
* 230 : Tanganica
* 350 : Tanzania
* 162 : Tartaria
* 128 : Tchecoslovaquia
* 335 : Terr. antartico da australia
* 341 : Terras austrais
* 231 : Territ. britanico do oceano indico
* 328 : Territorio de cocos
* 319 : Territorio de papua
* 329 : Timor
* 233 : Togo
* 330 : Tonga
* 232 : Transkei
* 280 : Tregua, estado
* 91 : Trinidad e tobago
* 234 : Tunisia
* 163 : Turcomenistao
* 281 : Turquia
* 331 : Tuvalu
* 164 : Tuvin
* 165 : Ucrania
* 166 : Udmurt
* 235 : Uganda
* 167 : Uniao sovietica
* 25 : Uruguai
* 168 : Uzbequistao
* 92 : Venezuela
* 282 : Vietna do norte
* 283 : Vietna do sul
* 169 : Yakut
* 236 : Zaire
* 237 : Zambia
* 239 : Zimbabwe

## NUM_PROC
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## CAR_INT
* Descrição: Caráter da internação
* Tipo: fator
* 1 : Eletivo
* 2 : Urgência
* 3 : Acidente no local trabalho ou a serv da empresa
* 4 : Acidente no trajeto para o trabalho
* 5 : Outros tipo de acidente de trânsito
* 6 : Out tp lesões e envenen por agent quím físicos

## TOT_PT_SP
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## CPF_AUT
* Descrição: *variável desconhecida*
* Nota: A documentação do DataSUS não especifica ou detalha o significado desta variável.
* Tipo: numérico

## HOMONIMO
* Descrição: Indicador se o paciente da AIH é homônimo de outra AIH
* Tipo: fator
* 0 : Não
* 1 : Sim

## NUM_FILHOS
* Descrição: Número de filhos do paciente
* Tipo: inteiro

## INSTRU
* Descrição: Grau de instrução do paciente
* Tipo: fator
* 1 : Analfabeto
* 2 : 1º grau
* 3 : 2º grau
* 4 : 3º grau
* 0;9 : NA

## CONTRACEP1
* Descrição: Tipo de contraceptivo utilizado
* Tipo: fator
* 1: LAM
* 2 : Ogino Kaus
* 3 : Temperatura basal
* 4 : Billings
* 5 : Cinto térmico
* 6 : DIU
* 7 : Diafragma
* 8 : Preservativo
* 9 : Espermicida
* 10 : Hormônio oral
* 11 : Hormônio injetável
* 12 : Coito interrompido
* 0;99 : NA

## CONTRACEP2
* Descrição: Tipo de contraceptivo utilizado
* Tipo: fator
* 1: LAM
* 2 : Ogino Kaus
* 3 : Temperatura basal
* 4 : Billings
* 5 : Cinto térmico
* 6 : DIU
* 7 : Diafragma
* 8 : Preservativo
* 9 : Espermicida
* 10 : Hormônio oral
* 11 : Hormônio injetável
* 12 : Coito interrompido
* 0;99 : NA

## GESTRISCO
* Descrição: Indicador se é gestante de risco
* Tipo: fator
* 0 : Não
* 1 : Sim

## INSC_PN
* Descrição: Número da gestante no pré-natal
* Tipo: texto

## SEQ_AIH5
* Descrição: Sequencial de longa permanência (AIH tipo 5)
* Tipo: fator
* 0 : Sequencial zerado
* 1 : Seq 1
* 2 : Seq 2
* 3 : Seq 3
* 4;999 : NA

## CBOR
* Descrição: Ocupação do paciente, segundo a Classificação Brasileira de Ocupações - CBO 
* Tipo: texto

## CNAER
* Descrição: Código de acidente de trabalho
* Tipo: texto

## VINCPREV
* Descrição: Vínculo com a previdência
* Tipo: fator
* 1 : Autônomo
* 2 : Desempregado
* 3 : Aposentado
* 4 : Não segurado
* 5 : Empregado
* 6 : Empregador
* 0;9 : NA

## GESTOR_COD
* Descrição: Motivo de autorização da AIH pelo Gestor
* Tipo: fator
* 1 : TEMPO DE PERMANENCIA
* 2 : IDADE MENOR
* 3 : IDADE MAIOR
* 4 : TEMPO DE PERMANENCIA E IDADE
* 5 : QUANTIDADE MAXIMA
* 7 : PERM.MENOR
* 8 : ID.MENOR
* 9 : ID.MENOR E PERM.MENOR
* 10 : ID.MAIOR
* 11 : ID.MAIOR E PERM.MENOR
* 14 : QTD
* 15 : QTD E PERM.MENOR
* 16 : QTD E ID.MENOR
* 17 : QTD E ID.MENOR E PERM.MENOR
* 18 : QTD E ID.MAIOR
* 19 : QTD E ID.MAIOR E PERM.MENOR
* 38 : CBO
* 39 : CBO E PERM.MENOR
* 40 : CBO E ID.MENOR
* 41 : CBO E ID.MENOR E PERM.MENOR
* 42 : CBO E ID.MAIOR
* 43 : CBO E ID.MAIOR E PERM.MENOR
* 46 : CBO E QTD
* 47 : CBO E QTD E PERM.MENOR
* 48 : CBO E QTD E ID.MENOR
* 49 : CBO E QTD E ID.MENOR E PERM.MENOR
* 50 : CBO E QTD E ID.MAIOR
* 51 : CBO E QTD E ID.MAIOR E PERM.MENOR
* 70 : TELEFONE
* 71 : TELEFONE E PERM.MENOR
* 72 : TELEFONE E ID.MENOR
* 73 : TELEFONE E ID.MENOR E PERM.MENOR
* 74 : TELEFONE E ID.MAIOR
* 75 : TELEFONE E ID.MAIOR E PERM.MENOR
* 78 : TELEFONE E QTD
* 79 : TELEFONE E QTD E PERM.MENOR
* 80 : TELEFONE E QTD E ID.MENOR
* 81 : TELEFONE E QTD E ID.MENOR E PERM.MENOR
* 82 : TELEFONE E QTD E ID.MAIOR
* 83 : TELEFONE E QTD E ID.MAIOR E PERM.MENOR
* 1 : TEMPO DE PERMANENCIA
* 102 : TELEFONE E CBO
* 103 : TELEFONE E CBO E PERM.MENOR
* 104 : TELEFONE E CBO E ID.MENOR
* 105 : TELEFONE E CBO E ID.MENOR E PERM.MENOR
* 106 : TELEFONE E CBO E ID.MAIOR
* 107 : TELEFONE E CBO E ID.MAIOR E PERM.MENOR
* 110 : TELEFONE E CBO E QTD
* 111 : TELEFONE E CBO E QTD E PERM.MENOR
* 112 : TELEFONE E CBO E QTD E ID.MENOR
* 113 : TELEFONE E CBO E QTD E ID.MENOR E PERM.MENOR
* 114 : TELEFONE E CBO E QTD E ID.MAIOR
* 115 : TELEFONE E CBO E QTD E ID.MAIOR E PERM.MENOR
* 134 : CNS
* 136 : CNS E ID. MENOR
* 137 : CNS E ID. MENOR E PERM. MENOR
* 138 : CNS E ID. MAIOR
* 139 : CNS E ID. MAIOR E PERM. MENOR
* 142 : CNS E QTD
* 143 : CNS E QTD E PERM. MENOR
* 144 : CNS E QTD E ID. MENOR
* 145 : CNS E QTD E ID. MENOR E PERM. MENOR
* 146 : CNS E QTD E ID. MAIOR
* 147 : CNS E QTD E ID. MAIOR E PERM. MENOR
* 166 : CNS E CBO
* 167 : CNS E CBO E PERM. MENOR
* 168 : CNS E CBO E ID. MENOR
* 169 : CNS E CBO E ID. MENOR E PERM. MENOR
* 170 : CNS E CBO E ID. MAIOR
* 171 : CNS E CBO E ID. MAIOR E PERM. MENOR
* 174 : CNS E CBO E QTD
* 175 : CNS E CBO E QTD E PERM. MENOR
* 176 : CNS E CBO E QTD E ID. MENOR
* 177 : CNS E CBO E QTD E ID. MENOR E PERM. MENOR
* 178 : CNS E CBO E QTD E ID. MAIOR
* 179 : CNS E CBO E QTD E ID. MAIOR E PERM. MENOR
* 198 : CNS E TELEFONE
* 199 : CNS E TELEFONE E PERM. MENOR
* 2 : IDADE MENOR
* 200 : CNS E TELEFONE E ID. MENOR
* 201 : CNS E TELEFONE E ID. MENOR E PERM. MENOR
* 202 : CNS E TELEFONE E ID. MAIOR
* 203 : CNS E TELEFONE E ID. MAIOR E PERM. MENOR
* 206 : CNS E TELEFONE E QTD
* 207 : CNS E TELEFONE E QTD E PERM. MENOR
* 208 : CNS E TELEFONE E QTD E ID. MENOR
* 209 : CNS E TELEFONE E QTD E ID. MENOR E PERM. MENOR
* 210 : CNS E TELEFONE E QTD E ID. MAIOR
* 211 : CNS E TELEFONE E QTD E ID. MAIOR E PERM. MENOR
* 230 : CNS E TELEFONE E CBO
* 231 : CNS E TELEFONE E CBO E PERM. MENOR
* 232 : CNS E TELEFONE E CBO E ID. MENOR
* 233 : CNS E TELEFONE E CBO E ID. MENOR E PERM. MENOR
* 234 : CNS E TELEFONE E CBO E ID. MAIOR
* 235 : CNS E TELEFONE E CBO E ID. MAIOR E PERM. MENOR
* 238 : CNS E TELEFONE E CBO E QTD
* 239 : CNS E TELEFONE E CBO E QTD E PERM. MENOR
* 240 : CNS E TELEFONE E CBO E QTD E ID. MENOR
* 241 : CNS E TELEFONE E CBO E QTD E ID. MENOR E PERM. MENOR
* 242 : CNS E TELEFONE E CBO E QTD E ID. MAIOR
* 243 : CNS E TELEFONE E CBO E QTD E ID. MAIOR E PERM. MENOR
* 3 : IDADE MAIOR
* 4 : TEMPO DE PERMANENCIA E IDADE
* 5 : QUANTIDADE MAXIMA
* 6 : CID
* 7 : PERM.MENOR
* 8 : ID.MENOR
* 9 : ID.MENOR E PERM.MENOR
* 10 : ID.MAIOR
* 11 : ID.MAIOR E PERM.MENOR
* 14 : QTD
* 15 : QTD E PERM.MENOR
* 16 : QTD E ID.MENOR
* 17 : QTD E ID.MENOR E PERM.MENOR
* 18 : QTD E ID.MAIOR
* 19 : QTD E ID.MAIOR E PERM.MENOR
* 22 : CID
* 23 : CID E PERM.MENOR
* 24 : CID E ID.MENOR
* 25 : CID E ID.MENOR E PERM.MENOR
* 26 : CID E ID.MAIOR
* 27 : CID E ID.MAIOR E PERM.MENOR
* 30 : CID E QTD
* 31 : CID E QTD E PERM.MENOR
* 32 : CID E QTD E ID.MENOR
* 33 : CID E QTD E ID.MENOR E PERM.MENOR
* 34 : CID E QTD E ID.MAIOR
* 35 : CID E QTD E ID.MAIOR E PERM.MENOR
* 38 : CBO
* 39 : CBO E PERM.MENOR
* 40 : CBO E ID.MENOR
* 41 : CBO E ID.MENOR E PERM.MENOR
* 42 : CBO E ID.MAIOR
* 43 : CBO E ID.MAIOR E PERM.MENOR
* 46 : CBO E QTD
* 47 : CBO E QTD E PERM.MENOR
* 48 : CBO E QTD E ID.MENOR
* 49 : CBO E QTD E ID.MENOR E PERM.MENOR
* 50 : CBO E QTD E ID.MAIOR
* 51 : CBO E QTD E ID.MAIOR E PERM.MENOR
* 70 : TELEFONE
* 71 : TELEFONE E PERM.MENOR
* 72 : TELEFONE E ID.MENOR
* 73 : TELEFONE E ID.MENOR E PERM.MENOR
* 74 : TELEFONE E ID.MAIOR
* 75 : TELEFONE E ID.MAIOR E PERM.MENOR
* 78 : TELEFONE E QTD
* 79 : TELEFONE E QTD E PERM.MENOR
* 80 : TELEFONE E QTD E ID.MENOR
* 81 : TELEFONE E QTD E ID.MENOR E PERM.MENOR
* 82 : TELEFONE E QTD E ID.MAIOR
* 83 : TELEFONE E QTD E ID.MAIOR E PERM.MENOR
* 102 : TELEFONE E CBO
* 103 : TELEFONE E CBO E PERM.MENOR
* 104 : TELEFONE E CBO E ID.MENOR
* 105 : TELEFONE E CBO E ID.MENOR E PERM.MENOR
* 106 : TELEFONE E CBO E ID.MAIOR
* 107 : TELEFONE E CBO E ID.MAIOR E PERM.MENOR
* 110 : TELEFONE E CBO E QTD
* 111 : TELEFONE E CBO E QTD E PERM.MENOR
* 112 : TELEFONE E CBO E QTD E ID.MENOR
* 113 : TELEFONE E CBO E QTD E ID.MENOR E PERM.MENOR
* 114 : TELEFONE E CBO E QTD E ID.MAIOR
* 115 : TELEFONE E CBO E QTD E ID.MAIOR E PERM.MENOR
* 134 : CNS
* 135 : CNS E PERM. MENOR
* 136 : CNS E ID. MENOR
* 137 : CNS E ID. MENOR E PERM. MENOR
* 138 : CNS E ID. MAIOR
* 139 : CNS E ID. MAIOR E PERM. MENOR
* 142 : CNS E QTD
* 143 : CNS E QTD E PERM. MENOR
* 144 : CNS E QTD E ID. MENOR
* 145 : CNS E QTD E ID. MENOR E PERM. MENOR
* 146 : CNS E QTD E ID. MAIOR
* 147 : CNS E QTD E ID. MAIOR E PERM. MENOR
* 166 : CNS E CBO
* 167 : CNS E CBO E PERM. MENOR
* 168 : CNS E CBO E ID. MENOR
* 169 : CNS E CBO E ID. MENOR E PERM. MENOR
* 170 : CNS E CBO E ID. MAIOR
* 171 : CNS E CBO E ID. MAIOR E PERM. MENOR
* 174 : CNS E CBO E QTD
* 175 : CNS E CBO E QTD E PERM. MENOR
* 176 : CNS E CBO E QTD E ID. MENOR
* 177 : CNS E CBO E QTD E ID. MENOR E PERM. MENOR
* 178 : CNS E CBO E QTD E ID. MAIOR
* 179 : CNS E CBO E QTD E ID. MAIOR E PERM. MENOR
* 198 : CNS E TELEFONE
* 199 : CNS E TELEFONE E PERM. MENOR
* 200 : CNS E TELEFONE E ID. MENOR
* 201 : CNS E TELEFONE E ID. MENOR E PERM. MENOR
* 202 : CNS E TELEFONE E ID. MAIOR
* 203 : CNS E TELEFONE E ID. MAIOR E PERM. MENOR
* 206 : CNS E TELEFONE E QTD
* 207 : CNS E TELEFONE E QTD E PERM. MENOR
* 208 : CNS E TELEFONE E QTD E ID. MENOR
* 209 : CNS E TELEFONE E QTD E ID. MENOR E PERM. MENOR
* 211 : CNS E TELEFONE E QTD E ID. MAIOR E PERM. MENOR
* 230 : CNS E TELEFONE E CBO
* 231 : CNS E TELEFONE E CBO E PERM. MENOR
* 232 : CNS E TELEFONE E CBO E ID. MENOR
* 233 : CNS E TELEFONE E CBO E ID. MENOR E PERM. MENOR
* 234 : CNS E TELEFONE E CBO E ID. MAIOR
* 235 : CNS E TELEFONE E CBO E ID. MAIOR E PERM. MENOR
* 238 : CNS E TELEFONE E CBO E QTD
* 239 : CNS E TELEFONE E CBO E QTD E PERM. MENOR
* 240 : CNS E TELEFONE E CBO E QTD E ID. MENOR
* 241 : CNS E TELEFONE E CBO E QTD E ID. MENOR E PERM. MENOR
* 242 : CNS E TELEFONE E CBO E QTD E ID. MAIOR
* 243 : CNS E TELEFONE E CBO E QTD E ID. MAIOR E PERM. MENOR

## GESTOR_TP
* Descrição: Tipo de gestor
* Tipo: inteiro

## GESTOR_CPF
* Descrição: Número do CPF do gestor
* Tipo: inteiro

## GESTOR_DT
* Descrição: Data de autorização do gestor, formato aaaammdd
* Tipo: data

## CNES
* Descrição: Código CNES do hospital
* Tipo: texto

## CNPJ_MANT
* Descrição: CNPJ da mantenedora
* Tipo: texto

## INFEHOSP
* Descrição: Status de infecção hospitalar
* Tipo: fator
* 0 : Não
* 1 : Sim

## CID_ASSO
* Descrição: CID causa
* Tipo: texto

## CID_MORTE
* Descrição: CID da morte
* Tipo: texto

## COMPLEX
* Descrição: Complexidade
* Tipo: fator
* 1 : Atenção básica
* 2 : Média complexidade
* 3 : Alta complexidade

## FINANC
* Descrição: Tipo de financiamento
* Tipo: fator
* 1 : Atenção Básica (PAB)
* 2 : Assistência Farmacêutica
* 4 : Fundo de Ações Estratégicas e Compensações FAEC
* 5 : Incentivo - MAC
* 6 : Média e Alta Complexidade (MAC)
* 7 : Vigilância em Saúde
* 0;9 : NA

## FAEC_TP
* Descrição: Subtipo de financiamento FAEC
* Tipo: fator
* 10000 : Atenção Básica (PAB)
* 20000 : Assistência Farmacêutica
* 40001 : Coleta de material
* 40002 : Diagnóstico em laboratório clínico
* 40003 : Coleta/exame anátomo-patológico colo uterino
* 40004 : Diagnóstico em neurologia
* 40005 : Diagnóstico em otorrinolaringologia/fonoaudiologia
* 40006 : Diagnóstico em psicologia/psiquiatria
* 40007 : Consultas médicas/outros profissionais de nível superior
* 40008 : Atenção domiciliar
* 40009 : Atendimento/acompanhamento em reabilitação física, mental, visual, auditiva e múltiplas defic
* 40010 : Atendimento/acompanhamento psicossocial
* 40011 : Atendimento/acompanhamento em saúde do idoso
* 40012 : Atendimento/acompanhamento de queimados
* 40013 : Atendimento/acompanhamento de diagnóstico de doenças endocrinas/metabólicas e nutricionais
* 40014 : Tratamento de doenças do sistema nervoso central e periférico
* 40015 : Tratamento de doenças do aparelho da visão
* 40016 : Tratamento em oncologia
* 40017 : Nefrologia
* 40018 : Tratamentos odontológicos
* 40019 : Cirurgia do sistema nervoso central e periférico
* 40020 : Cirurgias de ouvido, nariz e garganta
* 40021 : Deformidade labio-palatal e crânio-facial
* 40022 : Cirurgia do aparelho da visão
* 40023 : Cirurgia do aparelho circulatório
* 40024 : Cirurgia do aparelho digestivo, orgãos anexos e parede abdominal(inclui pré e pós operatório)
* 40025 : Cirurgia do aparelho geniturinário
* 40026 : Tratamento de queimados
* 40027 : Cirurgia reparadora para lipodistrofia
* 40028 : Outras cirurgias plásticas/reparadoras
* 40029 : Cirurgia orofacial
* 40030 : Sequenciais
* 40031 : Cirurgias em nefrologia
* 40032 : Transplantes de orgãos, tecidos e células
* 40033 : Medicamentos para transplante
* 40034 : OPM auditivas
* 40035 : OPM em odontologia
* 40036 : OPM em queimados
* 40037 : OPM em nefrologia
* 40038 : OPM para transplantes
* 40039 : Incentivos ao pré-natal e nascimento
* 40040 : Incentivo ao registro cívil de nascimento
* 40041 : Central Nacional de Regulação de Alta Complexidade (CNRAC)
* 40042 : Reguladores de Atividade hormonal - Inibidores de prolactina
* 40043 : Política Nacional de Cirurgias Eletivas
* 40044 : Redesignação e Acompanhamento
* 40045 : Projeto Olhar Brasil
* 40046 : Mamografia para Rastreamento
* 40047 : Projeto Olhar Brasil - Consulta
* 40048 : Projeto Olhar Brasil - Óculos
* 40049 : Implementar Cirg. CV Pediátrica
* 40050 : Cirurgias Eletivas - Componente I
* 40051 : Cirurgias Eletivas - Componente II
* 40052 : Cirurgias Eletivas - Componente III
* 40053 : Prótese Mamária - Exames
* 40054 : Prótese Mamária - Cirurgia
* 40055 : Transplante - Histocompatibilidade
* 40056 : Triagem Neonatal
* 40057 : Controle de qualidade do exame citopatológico do colo de útero
* 40058 : Exames do Leite Materno
* 40059 : Atenção as Pessoas em Situação de Violência Sexual
* 40060 : Sangue e Hemoderivados
* 40061 : Mamografia para rastreamento em faixa etária recomendada
* 40062 : Doenças Raras
* 40063 : Cadeiras de Rodas
* 40064 : Sistema de Frequencia Modulada Pessoal-FM
* 40065 : Medicamentos em Urgência
* 40066 : Cirurgias Eletivas - Componente Único
* 40067 : Atenção Especializada em Saúde Auditiva
* 40068 : Terapias Especializadas em Angiologia
* 21012 : FAEC CNRAC (21012-cód ant à tab unif-vál p/2008-01)
* 21014 : FAEC Eletiv(21014-cód ant à tab unif-vál p/2008-01)
* 50000 : Incentivo - MAC
* 60000 : Média e Alta Complexidade (MAC)
* 70000 : Vigilância em Saúde
* 80000 : Gestão do SUS

## REGCT
* Descrição: Regra contratual
* Tipo: fator
* 7100 : TABELA DE NAO GERACAO DE CREDITO POR PRODUCAO NA INTERNACAO E/OU AMBULATORIO
* 7101 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO NA MEDIA COMPLEXIDADE AMBULATORIAL
* 7102 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO NA MEDIA COMPLEXIDADE HOSPITALAR
* 7103 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO NA ALTA COMPLEXIDADE AMBULATORIAL
* 7104 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO NA ALTA COMPLEXIDADE HOSPITALAR
* 7105 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO PARA OS PROCEDIMENTOS FINANCIADOS COM O FAEC
* 7106 : ESTABELECIMENTO SEM GERAÇÃO DE CREDITO TOTAL - EXCLUINDO FAEC
* 7107 : ESTABELECIMENTO SEM GERACAO DE CREDITO NAS ACOES ESPEC. DE ODONTOLOGIA(INCENTIVO CEO I,II E III)
* 7108 : ESTABELECIMENTO SEM GERACAO DE CREDITO(INCENTIVO A SAUDE DO TRABALHADOR)
* 7109 : ESTABELECIMENTO SEM GERACAO DE CREDITO TOTAL-MEC
* 7110 : ESTABELECIMENTO DE SAUDE DA ESTRUTURA DO MINISTERIO DA SAUDE - SEM GERAÇAO DE CREDITO TOTAL
* 7111 : ESTABELECIMENTO DE SAUDE SEM GERACAO DE CREDITO - NASF, EXCETO FAEC
* 7112 : ESTABELECIMENTO SEM GERAÇÃO DE CREDITO TOTAL - INCLUINDO FAEC  - EXCLUSIVO PARA REDE SARAH
* 7113 : ESTABELECIMENTO SEM GERAÇÃO DE CREDITO TOTAL - INCLUINDO FAEC - OUTROS ESTABELECIMENTOS FEDERAIS
* 7114 : ESTABELECIMENTO DE SAÚDE SEM GERAÇÃO DE CRÉDITO TOTAL, INCLUSIVE FAEC - PRONTO ATENDIMENTO
* 7115 : ESTABELECIMENTO DE SAÚDE SEM GERAÇÃO DE CRÉDITO NA MÉDIA COMPLEXIDADE - HU/MEC
* 7116 : ESTABELECIMENTO DE SAÚDE SEM GERAÇÃO DE CRÉDITO NA MÉDIA COMPLEXIDADE - LRPD
* 7117 : Estabelecimento de Saúde sem geração de crédito na média complexidade (exceto OPM) - CER
* 0 : Sem regra contratual

## RACA_COR
* Descrição: Raça/cor do paciente
* Tipo: fator
* 1 : Branca
* 2 : Preta
* 3 : Parda
* 4 : Amarela
* 5 : Indígena
* 0;99: NA

## ETNIA
* Descrição: Etnia do paciente, se raça cor for indígena
* Tipo: fator
* 1 : ACONA (WAKONAS, NACONAS, JAKONA, ACORA�NES)
* 2 : AIKANA (AIKANA, MAS SAKA,TUBARAO)
* 3 : AJURU
* 4 : AKUNSU (AKUNT'SU)
* 5 : AMANAYE
* 6 : AMONDAWA
* 7 : ANAMBE
* 8 : APARAI (APALAI)
* 9 : APIAKA (APIACA)
* 10 : APINAYE (APINAJE/APINAIE/APINAGE)
* 11 : APURINA (APORINA, IPURINA, IPURINA, IPURI�NAN)
* 12 : ARANA (ARACUAI DO VALE DO JEQUITINHONHA)
* 13 : ARAPASO (ARAPACO)
* 14 : ARARA DE RONDONIA (KARO, URUCU, URUKU)
* 15 : ARARA DO ACRE (SHAWANAUA, AMAWAKA)
* 16 : ARARA DO ARIPUANA (ARARA DO BEIRADAO/ARI�PUANA)
* 17 : ARARA DO PARA (UKARAGMA, UKARAMMA)
* 18 : ARAWETE (ARAUETE)
* 19 : ARIKAPU (ARICAPU, ARIKAPO, MASUBI, MAXUBI)
* 20 : ARIKEM (ARIQUEN, ARIQUEME, ARIKEME)
* 21 : ARIKOSE (ARICOBE)
* 22 : ARUA
* 23 : ARUAK (ARAWAK)
* 24 : ASHANINKA (KAMPA)
* 25 : ASURINI DO TOCANTINS (AKUAWA/AKWAWA)
* 26 : ASURINI DO XINGU (AWAETE)
* 27 : ATIKUM (ATICUM)
* 28 : AVA - CANOEIRO
* 29 : AWETI (AUETI/AUETO)
* 30 : BAKAIRI (KURA, BACAIRI)
* 31 : BANAWA YAFI (BANAWA, BANAWA-JAFI)
* 32 : BANIWA (BANIUA, BANIVA, WALIMANAI, WAKUE�NAI)
* 33 : BARA (WAIPINOMAKA)
* 34 : BARASANA (HANERA)
* 35 : BARE
* 36 : BORORO (BOE)
* 37 : BOTOCUDO (GEREN)
* 38 : CANOE
* 39 : CASSUPA
* 40 : CHAMACOCO
* 41 : CHIQUITANO (XIQUITANO)
* 42 : CIKIYANA (SIKIANA)
* 43 : CINTA LARGA (MATETAMAE)
* 44 : COLUMBIARA (CORUMBIARA)
* 45 : DENI
* 46 : DESANA (DESANA, DESANO, DESSANO, WIRA, UMUKOMASA)
* 47 : DIAHUI (JAHOI, JAHUI, DIARROI)
* 48 : ENAWENE-NAWE (SALUMA)
* 49 : FULNI-O
* 50 : GALIBI (GALIBI DO OIAPOQUE, KARINHA)
* 51 : GALIBI MARWORNO (GALIBI DO UACA, ARUA)
* 52 : GAVIAO DE RONDONIA (DIGUT)
* 53 : GAVIAO KRIKATEJE
* 54 : GAVIAO PARKATEJE (PARKATEJE)
* 55 : GAVIAO PUKOBIE (PUKOBIE, PYKOPJE, GAVIAO DO MARANH
* 56 : GUAJA (AWA, AVA)
* 57 : GUAJAJARA (TENETEHARA)
* 58 : GUARANI KAIOWA (PAI TAVYTERA)
* 59 : GUARANI M'BYA
* 60 : GUARANI NANDEVA (AVAKATUETE, CHIRIPA, NHANDEWA, AV
* 61 : GUATO
* 62 : HIMARIMA (HIMERIMA)
* 63 : INGARIKO (INGARICO, AKAWAIO, KAPON)
* 64 : IRANXE (IRANTXE)
* 65 : ISSE
* 66 : JABOTI (JABUTI, KIPIU, YABYTI)
* 67 : JAMAMADI (YAMAMADI, DJEOROMITXI)
* 68 : JARAWARA
* 69 : JIRIPANCO (JERIPANCO, GERIPANCO)
* 70 : JUMA (YUMA)
* 71 : JURUNA
* 72 : JURUTI (YURITI)
* 73 : KAAPOR (URUBU-KAAPOR, KA'APOR, KAAPORTE)
* 74 : KADIWEU (CADUVEO, CADIUEU)
* 75 : KAIABI (CAIABI, KAYABI)
* 76 : KAIMBE (CAIMBE)
* 77 : KAINGANG (CAINGANGUE)
* 78 : KAIXANA (CAIXANA)
* 79 : KALABASSA (CALABASSA, CALABACAS)
* 80 : KALANCO
* 81 : KALAPALO (CALAPALO)
* 82 : KAMAYURA (CAMAIURA, KAMAIURA)
* 83 : KAMBA (CAMBA)
* 84 : KAMBEBA (CAMBEBA, OMAGUA)
* 85 : KAMBIWA (CAMBIUA)
* 86 : KAMBIWA PIPIPA (PIPIPA)
* 87 : KAMPE
* 88 : KANAMANTI (KANAMATI, CANAMANTI)
* 89 : KANAMARI (CANAMARI, KANAMARY, TUKUNA)
* 90 : KANELA APANIEKRA (CANELA)
* 91 : KANELA RANKOKAMEKRA (CANELA)
* 92 : KANINDE
* 93 : KANOE (CANOE)
* 94 : KANTARURE (CANTARURE)
* 95 : KAPINAWA (CAPINAUA)
* 96 : KARAJA (CARAJA)
* 97 : KARAJA/JAVAE (JAVAE)
* 98 : KARAJA/XAMBIOA (KARAJA DO NORTE)
* 99 : KARAPANA (CARAPANA, MUTEAMASA, UKOPINO�PONA)
* 100 : KARAPOTO (CARAPOTO)
* 101 : KARIPUNA (CARIPUNA)
* 102 : KARIPUNA DO AMAPA (CARIPUNA)
* 103 : KARIRI (CARIRI)
* 104 : KARIRI-XOCO (CARIRI-CHOCO)
* 105 : KARITIANA (CARITIANA)
* 106 : KATAWIXI (KATAUIXI,KATAWIN, KATAWISI, CATAUICHI)
* 107 : KATUENA (CATUENA, KATWENA)
* 108 : KATUKINA (PEDA DJAPA)
* 109 : KATUKINA DO ACRE
* 110 : KAXARARI (CAXARARI)
* 111 : KAXINAWA (HUNI-KUIN, CASHINAUA, CAXINAUA)
* 112 : KAXIXO
* 113 : KAXUYANA (CAXUIANA)
* 114 : KAYAPO (CAIAPO)
* 115 : KAYAPO KARARAO (KARARAO)
* 116 : KAYAPO TXUKAHAMAE (TXUKAHAMAE)
* 117 : KAYAPO XICRIM (XIKRIN)
* 118 : KAYUISANA (CAIXANA, CAUIXANA, KAIXANA)
* 119 : KINIKINAWA (GUAN, KOINUKOEN, KINIKINAO)
* 120 : KIRIRI
* 121 : KOCAMA (COCAMA, KOKAMA)
* 122 : KOKUIREGATEJE
* 123 : KORUBO
* 124 : KRAHO (CRAO, KRAO)
* 125 : KREJE (KRENYE)
* 126 : KRENAK (BORUN, CRENAQUE)
* 127 : KRIKATI (KRINKATI)
* 128 : KUBEO (CUBEO, COBEWA, KUBEWA, PAMIWA, CU�BEU)
* 129 : KUIKURO (KUIKURU, CUICURO)
* 130 : KUJUBIM (KUYUBI, CUJUBIM)
* 131 : KULINA PANO (CULINA)
* 132 : KULINA/MADIHA (CULINA, MADIJA, MADIHA)
* 133 : KURIPAKO (CURIPACO, CURRIPACO, CORIPACO, WAKUENAI)
* 134 : KURUAIA (CURUAIA)
* 135 : KWAZA (COAIA, KOAIA)
* 136 : MACHINERI (MANCHINERI, MANXINERI)
* 137 : MACURAP (MAKURAP)
* 138 : MAKU DOW (DOW)
* 139 : MAKU HUPDA (HUPDA)
* 140 : MAKU NADEB (NADEB)
* 141 : MAKU YUHUPDE (YUHUPDE)
* 142 : MAKUNA (MACUNA, YEBA-MASA)
* 143 : MAKUXI (MACUXI, MACHUSI, PEMON)
* 144 : MARIMAM (MARIMA)
* 145 : MARUBO
* 146 : MATIPU
* 147 : MATIS
* 148 : MATSE (MAYORUNA)
* 149 : MAXAKALI (MAXACALI)
* 150 : MAYA (MAYA)
* 151 : MAYTAPU
* 152 : MEHINAKO (MEINAKU, MEINACU)
* 153 : MEKEN (MEQUEM, MEKHEM, MICHENS)
* 154 : MENKY (MYKY, MUNKU, MENKI, MYNKY)
* 155 : MIRANHA (MIRANHA, MIRANA)
* 156 : MIRITI TAPUIA (MIRITI-TAPUYA, BUIA-TAPUYA)
* 157 : MUNDURUKU (MUNDURUCU)
* 158 : MURA
* 159 : NAHUKWA (NAFUQUA)
* 160 : NAMBIKWARA DO CAMPO (HALOTESU, KITHAULU, WAKALITES
* 161 : NAMBIKWARA DO NORTE (NEGAROTE ,MAMAIN�DE, LATUNDE,
* 162 : NAMBIKWARA DO SUL (WASUSU ,HAHAINTESU, ALANTESU, W
* 163 : NARAVUTE (NARUVOTO)
* 164 : NAWA (NAUA)
* 165 : NUKINI (NUQUINI, NUKUINI)
* 166 : OFAIE (OFAYE-XAVANTE)
* 167 : ORO WIN
* 168 : PAIAKU (JENIPAPO-KANINDE)
* 169 : PAKAA NOVA (WARI, PACAAS NOVOS)
* 170 : PALIKUR (AUKWAYENE, AUKUYENE, PALIKU'ENE)
* 171 : PANARA (KRENHAKARORE , KRENAKORE, KRENA�KARORE)
* 172 : PANKARARE (PANCARARE)
* 173 : PANKARARU (PANCARARU)
* 174 : PANKARARU KALANKO (KALANKO)
* 175 : PANKARARU KARUAZU (KARUAZU)
* 176 : PANKARU (PANCARU)
* 177 : PARAKANA (PARACANA, APITEREWA, AWAETE)
* 178 : PARECI (PARESI, HALITI)
* 179 : PARINTINTIN
* 180 : PATAMONA (KAPON)
* 181 : PATAXO
* 182 : PATAXO HA-HA-HAE
* 183 : PAUMARI (PALMARI)
* 184 : PAUMELENHO
* 185 : PIRAHA (MURA PIRAHA)
* 186 : PIRATUAPUIA (PIRATAPUYA, PIRATAPUYO, PIRA�TAPUYA,
* 187 : PITAGUARI
* 188 : POTIGUARA
* 189 : POYANAWA (POIANAUA)
* 190 : RIKBAKTSA (CANOEIROS, ERIGPAKTSA)
* 191 : SAKURABIAT (MEKENS, SAKIRABIAP, SAKIRABIAR)
* 192 : SATERE-MAWE (SATERE-MAUE)
* 193 : SHANENAWA (KATUKINA)
* 194 : SIRIANO (SIRIA-MASA)
* 195 : SURIANA
* 196 : SURUI DE RONDONIA (PAITER)
* 197 : SURUI DO PARA (AIKEWARA)
* 198 : SUYA (SUIA/KISEDJE)
* 199 : TAPAYUNA (BEICO-DE-PAU)
* 200 : TAPEBA
* 201 : TAPIRAPE (TAPI'IRAPE)
* 202 : TAPUIA (TAPUIA-XAVANTE, TAPUIO)
* 203 : TARIANO (TARIANA, TALIASERI)
* 204 : TAUREPANG (TAULIPANG, PEMON, AREKUNA, PA�GEYN)
* 205 : TEMBE
* 206 : TENHARIM
* 207 : TERENA
* 208 : TICUNA (TIKUNA, TUKUNA, MAGUTA)
* 209 : TINGUI BOTO
* 210 : TIRIYO EWARHUYANA (TIRIYO, TRIO, TARONA, YAWI, PIA
* 211 : TIRIYO KAH'YANA (TIRIYO, TRIO, TARONA, YAWI, PIANO
* 212 : TIRIYO TSIKUYANA (TIRIYO, TRIO, TARONA, YAWI, PIAN
* 213 : TORA
* 214 : TREMEMBE
* 215 : TRUKA
* 216 : TRUMAI
* 217 : TSOHOM DJAPA (TSUNHUM-DJAPA)
* 218 : TUKANO (TUCANO, YE'PA-MASA, DASEA)
* 219 : TUMBALALA
* 220 : TUNAYANA
* 221 : TUPARI
* 222 : TUPINAMBA
* 223 : TUPINIQUIM
* 224 : TURIWARA
* 225 : TUXA
* 226 : TUYUKA (TUIUCA, DOKAPUARA, UTAPINOMAKA�PHONA)
* 227 : TXIKAO (TXICAO, IKPENG)
* 228 : UMUTINA (OMOTINA, BARBADOS)
* 229 : URU-EU-WAU-WAU (URUEU-UAU-UAU, URUPAIN, URUPA)
* 230 : WAI WAI HIXKARYANA (HIXKARYANA)
* 231 : WAI WAI KARAFAWYANA (KARAFAWYANA, KARA�PAWYANA)
* 232 : WAI WAI XEREU (XEREU)
* 233 : WAI WAI KATUENA (KATUENA)
* 234 : WAI WAI MAWAYANA (MAWAYANA)
* 235 : WAIAPI (WAYAMPI, OYAMPI, WAYAPY, )
* 236 : WAIMIRI ATROARI (KINA)
* 237 : WANANO (UANANO, WANANA)
* 238 : WAPIXANA (UAPIXANA, VAPIDIANA, WAPISIANA, WAPISHAN
* 239 : WAREKENA (UAREQUENA, WEREKENA)
* 240 : WASSU
* 241 : WAURA (UAURA, WAUJA)
* 242 : WAYANA (WAIANA, UAIANA)
* 243 : WITOTO (UITOTO, HUITOTO)
* 244 : XAKRIABA (XACRIABA)
* 245 : XAVANTE (A'UWE, AKWE, AWEN, AKWEN)
* 246 : XERENTE (AKWE, AWEN, AKWEN)
* 247 : XETA
* 248 : XIPAIA (SHIPAYA, XIPAYA)
* 249 : XOKLENG (SHOKLENG, XOCLENG)
* 250 : XOKO (XOCO, CHOCO)
* 251 : XUKURU (XUCURU)
* 252 : XUKURU KARIRI (XUCURU-KARIRI)
* 253 : YAIPIYANA
* 254 : YAMINAWA (JAMINAWA, IAMINAWA)
* 255 : YANOMAMI NINAM (IANOMAMI, IANOAMA, XIRIA�NA)
* 256 : YANOMAMI SANUMA (IANOMAMI, IANOAMA, XI�RIANA)
* 257 : YANOMAMI YANOMAM (IANOMAMI, IANOAMA, XI�RIANA)
* 258 : YAWALAPITI (IAUALAPITI)
* 259 : YAWANAWA (IAUANAUA)
* 260 : YEKUANA (MAIONGON, YE'KUANA, YEKWANA, MAYONGONG)
* 261 : YUDJA (JURUNA, YURUNA)
* 262 : ZO'E (POTURU)
* 263 : ZORO (PAGEYN)
* 264 : ZURUAHA (SOROWAHA, SURUWAHA)
* 0;9999 : NA

## SEQUENCIA
* Descrição: Sequencial da AIH na remessa
* Tipo: texto

## REMESSA
* Descrição: Número da remessa
* Tipo: texto

## AUD_JUST
* Descrição: Justificativa do auditor para aceitação da AIH sem o número do Cartão Nacional de Saúde
* Tipo: texto

## SIS_JUST
* Descrição: Justificativa do estabelecimento para aceitação da AIH sem o número do Cartão Nacional de Saúde
* Tipo: texto

## VAL_SH_FED
* Descrição: Valor do complemento federal de serviços hospitalares. Está incluído no valor total da AIH
* Tipo: numérico

## VAL_SP_FED
* Descrição: Valor do complemento federal de serviços federais. Está incluído no valor total da AIH
* Tipo: numérico

## VAL_SH_GES
* Descrição: Valor do complemento do gestor (estadual ou municipal) de serviços hospitalares. Está incluído no valor total da AIH
* Tipo: numérico

## VAL_SP_GES
* Descrição: Valor do complemento do gestir (estadual ou municipal) de serviços profissionais. Está incluído no valor total da AIH
* Tipo: numérico

## VAL_UCI
* Descrição: Valor de UCI
* Tipo: numérico

## MARCA_UCI
* Descrição: Tipo de UCI utilizada pelo paciente
* Tipo: fator
* 0 : Não utilizou UCI
* 1 : Unidade de cuidados intermed neonatal convencional
* 2 : Unidade de cuidados intermed neonatal canguru
* 3 : Unidade intermediária neonatal
* 88 : Utilizou dois tipos de leitos UCI

## DIAGSEC1
* Descrição: Diagnóstico secundário 1
* Tipo: texto

## DIAGSEC2
* Descrição: Diagnóstico secundário 2
* Tipo: texto

## DIAGSEC3
* Descrição: Diagnóstico secundário 3
* Tipo: texto

## DIAGSEC4
* Descrição: Diagnóstico secundário 4
* Tipo: texto

## DIAGSEC5
* Descrição: Diagnóstico secundário 5
* Tipo: texto

## DIAGSEC6
* Descrição: Diagnóstico secundário 6
* Tipo: texto

## DIAGSEC7
* Descrição: Diagnóstico secundário 7
* Tipo: texto

## DIAGSEC8
* Descrição: Diagnóstico secundário 8
* Tipo: texto

## DIAGSEC9
* Descrição: Diagnóstico secundário 9
* Tipo: texto

## TPDISEC1
* Descrição: Tipo de diagnóstico secundário 1
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC2
* Descrição: Tipo de diagnóstico secundário 2
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC3
* Descrição: Tipo de diagnóstico secundário 3
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC4
* Descrição: Tipo de diagnóstico secundário 4
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC5
* Descrição: Tipo de diagnóstico secundário 5
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC6
* Descrição: Tipo de diagnóstico secundário 6
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC7
* Descrição: Tipo de diagnóstico secundário 7
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC8
* Descrição: Tipo de diagnóstico secundário 8
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA

## TPDISEC9
* Descrição: Tipo de diagnóstico secundário 9
* Tipo: fator
* 1 : Pré-existente
* 2 : Adquirido
* 0 : NA