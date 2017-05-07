# SIH-RD

A documentação apresentada pelo DataSUS para os microdados do SIH é insuficiente, muitas vezes não contendo os códigos utilizados nas variáveis. Desta forma, foi necessário recorrer a outros documentos, conforme listado abaixo.

DISSERANDREIA: http://www.arca.fiocruz.br/bitstream/icict/2372/1/ENSP_Disserta%C3%A7%C3%A3o_Santos_Andr%C3%A9ia_Cristina.pdf

MANUALAUDITSP: http://www.saude.sp.gov.br/resources/ses/perfil/gestor/homepage/auditoria/manuais/manual_auditoria_no_sus.pdf

## Especialidade do leito (ESPEC)

Os códigos foram extraídos de DISSERANDREIA, página 54. 

Foi encontrado em alguns arquivos SIHRD de teste o código 87, que não foi identificado em nenhuma documentação.

## Identificação da AIH (IDENT)

Os códigos foram extraídos de DISSERANDREIA, página 54. 


## Data de nascimento (NASC)

O formato do campo foi alterado para dd-mm-aaaa.


## Sexo (SEXO)

Os códigos foram extraídos de DISSERANDREIA, página 59. 

## Tipo de UTI utilizada pelo paciente (MARCA_UTI)

Os códigos foram extraídos de MANUALAUDITSP, página 88. 

Diversos códigos encontrados em arquivos de teste não estão documentados.

## Valor de UTI (VAL_UT)

Originalmente, os valores de VAL_UT para AIHs cuja MARCA_UTI é igual a 0 ("Leito sem especialidade ou não utilizou UTI") vem preenchidos com o valor 0. Nestes casos, os valores foram alterados para NA.


## Data de internação (DI_INTER)

O formato do campo foi alterado para dd-mm-aaaa.

## Data de saída (DI_SAIDA)

O formato do campo foi alterado para dd-mm-aaaa.

## Diagnóstico secundário (DIAG_SECUN)

O código do diagnóstico secundário é apresentado como 0000 para AIHs emitidas a partir de janeiro de 2015. Nestes casos, o valor 0000 foi trocado para NA.

## Idade (IDADE)

Os códigos foram extraídos de MANUALAUDITSP, página 90. 

## Método contraceptivo (CONTRACEP1 e CONTRACEP2)

Os códigos foram extraídos de DISSERANDREIA, página 67. 

## Vínculo com a previdência (VINCPREV)

Os códigos foram extraídos de DISSERANDREIA, página 67. 

## Outros procedimentos

* As variáveis apresentadas como zeradas pelo DataSUS são retiradas pela função `datasusProcess`.