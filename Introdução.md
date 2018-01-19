## Pré-requisitos

* É necessário instalação do R na versão 3.3.0 ou superior

## Instalação

Para instalar o pacote, use:

```r
install.packages("devtools")
devtools::install_github("rfsaldanha/microdatasus")
```

Durante a instalação, dependências do pacote serão instaladas caso sejam necessárias.

## Utilização

Para começar a utilizar o pacote, carregue-o desta forma:

```r
library(microdatasus)
```

A função `fetch_datasus` realiza o download dos dados. Para o processamento, utilize a função apropriada de acodo com o Sistema de Informação em Saúde acessado: `process_sim`, `process_sinasc` ou `process_sih`.