## Objetivo

A função `datasusProcess` é responsável pelo pré-processamento dos dados baixados do DataSUS através da função `datasusFetch`.

## Exemplos de uso

```r
dados <- datasusProcess(dados, "SIM-DO")
dados <- datasusProcess(dados, "SIM-DO", dadosMunRes = FALSE)
```

## Argumentos

A função aceita os seguintes argumentos:
* `data` : `data.frame` criado pelo função `datasusFetch`.
* `sistema` :  Sistema de informações
* `dadosMunRes`: Dados do município de residência

### data
* Obrigatório.
* Deve ser o `data.frame` que recebeu o resultado da função `datasusFetch` sem nenhuma modificação. A função `datasusProcess` deve ser usada logo após a função `datasusFetch`.

### sistema
* Obrigatório.
* Aceita: SIM-DO, SIM-DOFET, SIM-DOEXT, SIM-DOINF, SIM-DOMAT
* Acompanhe o acréscimo de novos sistemas no [link](https://github.com/rfsaldanha/downloadDataSUS/projects/2)

## Detalhes
* Leia as páginas de convenções do sistema para conhecer as variáveis e saber como elas foram pré-processadas.

### dadosMunRes
* Opcional. Toma como padrão `dadosMunRes = TRUE`.
* Acrescenta ao `data.frame` informações sobre o município de residência, como nome completo, latitude e longitude.