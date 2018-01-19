## Objetivo

A função `process_sinasc ` é responsável pelo pré-processamento dos dados do SINASC baixados do DataSUS através da função `fetch_datasus`.

## Exemplos de uso

```r
dados <- fetch_datasus(year_start = 2011, year_end = 2011, uf = "RJ", information_system = "SINASC")
dados <- process_sinasc(dados, municipality_data = FALSE)
```

## Argumentos

A função aceita os seguintes argumentos:
* `data` : `data.frame` criado pelo função `fetch_datasus`.
* `municipality_data`: Dados do município de residência

### data
* Obrigatório.
* Deve ser o `data.frame` que recebeu o resultado da função `fetch_datasus ` sem nenhuma modificação.

### municipality_data
* Opcional. Toma como padrão `dadosMunRes = TRUE`.
* Acrescenta ao `data.frame` informações sobre o município de residência, como nome completo, latitude e longitude.

## Detalhes
* Leia a páginas de convenções do sistema para conhecer as variáveis e saber como elas foram pré-processadas.