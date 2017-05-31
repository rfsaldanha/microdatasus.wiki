## Pré-requisitos

* É necessário instalação do R na versão 3.3.0 ou superior

## Instalação

Para a instalação do pacote, é necessário o pacote `devtools`. Para instalar o pacote, use:

```r
install.packages("devtools")
devtools::install_github("rfsaldanha/downloadDataSUS")
```

Durante a instalação, dependências do pacote serão instaladas caso não sejam necessárias.

## Utilização

Para começar a utilizar o pacote, carregue-o desta forma:

```r
library(downloadDataSUS)
```
O pacote se divide em duas funções básicas: `datasusFetch` para download dos dados e `datasusProcess` para pré-processamento dos dados.

Um exemplo de uso:

```r
library(downloadDataSUS)

dados <- datasusFetch(anoIni = 2013, anoFim = 2014, uf = "RJ", sistema = "SIM-DO")
dados <- datasusProcess(dados, "SIM-DO")

head(dados)
str(dados)
```
Neste exemplo, dados de 2013 a 2014 do Sistema de Informações de Mortalidade para o estado do Rio de Janeiro são baixados e pré-processados para uso.

A utilização destas funções é detalhada nas páginas [datasusFetch](datasusFetch) e [datasusProcess](datasusProcess).