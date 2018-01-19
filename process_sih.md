## Objetivo

A função `process_sinasc ` é responsável pelo pré-processamento dos dados do SINASC baixados do DataSUS através da função `fetch_datasus`.

## Exemplo de uso

```r
dados <- fetch_datasus(year_start = 2011, month_start = 1, year_end = 2011, month_end = 2, uf = "RJ", information_system = "SIH-RD")
dados <- process_sih(dados)
```

## Argumentos

A função aceita os seguintes argumentos:
* `data` : `data.frame` criado pelo função `fetch_datasus`.
* `information_system` : subsistema do SIH.
* `municipality_data`: Dados do município de residência

### data
* Obrigatório.
* Deve ser o `data.frame` que recebeu o resultado da função `fetch_datasus ` sem nenhuma modificação.

### information_system
* Obrigatório. Toma como padrão `information_system = "SIH-RD"`.
* Deve indicar um subsistema do AIH. Atualmente, apenas o AIH-RD está implementado.

### municipality_data
* Opcional. Toma como padrão `dadosMunRes = TRUE`.
* Acrescenta ao `data.frame` informações sobre o município de residência, como nome completo, latitude e longitude.

## Detalhes
* Leia a páginas de convenções do sistema para conhecer as variáveis e saber como elas foram pré-processadas.