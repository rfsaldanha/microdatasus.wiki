## Objetivo

A função `datasusFetch` é responsável pelo download de dados do site do DataSUS para um `data.frame` no R.

## Exemplos de uso

```r
dados <- datasusFetch(anoIni = 2010, anoFim = 2010, uf = "DF", sistema = "SIM-DO")
dados <- datasusFetch(anoIni = 2010, anoFim = 2011, uf = "CE", sistema = "SIM-DOFET")
dados <- datasusFetch(anoIni = 2011, anoFim = 2013, uf = "all", sistema = "SIM-DOINF")
dados <- datasusFetch(anoIni = 2013, anoFim = 2014, uf = "RJ", sistema = "SIM-DO", vars = c("SEXO", "CAUSABAS"))
```

## Argumentos

A função aceita os seguintes argumentos:
* `anoIni` : Ano inicial.
* `mesIni` : Mês inicial.
* `anoFim` : Ano final.
* `mesFim` : Mês final.
* `uf` : Unidade Federativa.
* `sistema` : Sistema de informações.
* `vars` :  Variáveis de interesse.

### anoIni
* Obrigatório.
* Em um período de tempo, específica o primeiro ano dos dados.
* Deve ser informado no formato `YYYY`. Exemplo: `2014`

### mesIni
* Necessário apenas para o sistema SIH.
* Em um período de tempo, específica o primeiro mês dos dados.
* Deve ser informado no formato `MM`. Exemplo: `01` para janeiro.

### anoFim
* Obrigatório.
* Em um período de tempo, específica o último ano dos dados.
* Deve ser informado no formato `YYYY`. Exemplo: `2014`

### mesFim
* Necessário apenas para o sistema SIH.
* Em um período de tempo, específica o último mês dos dados.
* Deve ser informado no formato `MM`. Exemplo: `01` para janeiro.

### uf
* Obrigatório. Por padrão utiliza `uf = "all"`.
* Para especificar um estado, utilize a sigla em maiúsculo do mesmo. Por exemplo: `uf = "MG"`.
* Para todos os estados, utilize `uf = "all"`.
* Os sistemas SIM-DOFET, SIM-DOEXT, SIM-DOINF e SIM-DOMAT não são fornecidos por UF pelo DataSUS. Nestes casos, este argumento é ignorado.
* A especificação de `uf` não implica em realizar o download exaustivo de todos os dados referentes a uma UF. Esta especificação realiza o download dos dados que foram agrupados no arquivo do DataSUS com o nome desta UF. Para ser exaustivo, realize o download de todos os estados e faça um filtro de acordo com a UF de residência.

### sistema
* Obrigatório. Por padrão utiliza `sistema = "SIM-DO"`.
* Aceita: SIM-DO, SIM-DOFET, SIM-DOEXT, SIM-DOINF, SIM-DOMAT, SINASC, SIH-RD, SIH-RJ, SIH-SP, SIH-ER, CNES-LT, CNES-ST, CNES-DC, CNES-EQ, CNES-SR, CNES-HB, CNES-PF, CNES-EP, CNES-RC, CNES-IN, CNES-EE, CNES-EF, CNES-GM.
* Acompanhe a inclusão de mais sistemas neste [link](https://github.com/rfsaldanha/downloadDataSUS/projects/1).

### vars
* Opcional. Como padrão, mantém todas as variáveis do banco.
* Para especificar as variáveis de interesse, informe um vetor. Exemplo: `vars = c("SEXO", "CAUSABAS")`.

## Detalhes
* Para a utilização desta função é necessário que o computador esteja conectado à Internet e que o site FTP do DataSUS esteja funcionando corretamente.
* Ao tentar realizar o download de dados de um período em que não haja dados disponíveis ou se ocorrer alguma falha na Internet durante o processo de download, a função `datasusFetch` irá realizar o download dos dados que estejam disponíveis e informar quais arquivos não puderam ser baixados. **Esteja atento às mensagens do processo de download**.
* Esta função baixa os arquivos DBC do site do DataSUS para uma pasta temporária e os lê através do pacote `read.dbc`.
* Após o download, os arquivos DBC são apagados do computador, restando apenas o `data.frame` de descarga especificado no R.
* Alguns sistemas de informação apresentam variáveis diferentes no decorrer dos anos. Ao realizar o download de dados nestes períodos, a função `datasusFetch` acrescenta as variáveis novas preenchendo automaticamente com `NA` os registros de anos em que ela não existia através da função `plyr::rbind.fill`.