# Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| :---: | :---: | :---: | :---: |
| 14/09/2017 | 0.1 | Abertura do documento | Diego Resende, João Vitor, Lucas Gomes, Victor Alves |
| 18/09/2017 | 0.2 | | Bruno Dantas, João Vitor, Paulo Victor |

                                                                                            
# Sumário

[1. Objetivo](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#1-introdu%C3%A7%C3%A3o)<br /><br />
[2. Como deve ser feito](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#2-representa%C3%A7%C3%A3o-da-arquitetura)<br /><br />
[3. Identação e Espaçamento](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#3-metas-de-arquitetura)<br /><br />
[4. Sintaxe](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#4-vis%C3%A3o-de-casos-de-uso)<br /><br />
[5. Importações](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#5-vis%C3%A3o-l%C3%B3gica)<br /><br />
[6. Comentários](https://github.com/fga-gpp-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura#6-vis%C3%A3o-de-implementa%C3%A7%C3%A3o)<br /><br />




## 1. Objetivo

Este documento tem como objetivo deixar explícito como o software Classificação de Risco Pediátrico deve ser programado.


## 2. Como deve ser feito

A linguagem utilizada neste projeto é o Python com o framework Django. Como uma boa prática de programação todos os métodos, marcadores, variáveis , classes, constantes, exceções, coleções, nomenclatura, sintaxe e os comentários devem seguir o idioma padrão da linguagem, neste caso o inglês.


## 3. Indentação e Espaçamento

O nível de recuo deve ser de apenas quatros espaços em vez do TAB. Esse é o padrão da linguagem Python. Cada linha deve possuir no máximo 79 caracteres e ao finalizar um método deve-se pular apenas uma linha para o início de outro método.


## 4. Sintaxe

### 4.1 Aspas de Strings
No python aspas simples e duplas são as mesmas coisas. Porém por padrão serão utilizadas aspas duplas em todas strings.

### 4.2 Espaços em brancos em expressões e condições
#### Dentro de de parênteses, colchetes e chaves

##### Exemplo Bom:
```ruby
spam(ham[1], {eggs: 2})
```
##### Exemplo Ruim: 

```ruby
spam( ham[ 1 ], { eggs: 2 } )
```

#### Entre uma vírgula e fechamento de parêntese

##### Exemplo Bom:
```ruby
foo = (0,)
```
##### Exemplo Ruim:
```ruby
bar = (0, )
```
#### Imediatamente antes de vírgula, ponto vírgula e dois pontos

##### Exemplo Bom:
```ruby
if x == 4: print x, y; x, y = y, x
```
#### Exemplo Ruim:
```ruby
if x == 4 : print x , y ; x , y = y , x
```

## Importações 

#### Importações sempre devem ser feitas em linhas separadas.
##### Exemplo Bom:
```ruby
import os
import sys
```
##### Exemplo Ruim:
```ruby
import os,sys
```

##### Sem problemas dessa forma:
```ruby
from subprocess import Popen, PIPE
```

## Comentários

#### Os comentários devem ser frases completas, e iniciadas com letras maiúsculas.

##### Exemplo Bom
```ruby
# I'm a long comment, you should've notice that my lenght is being
# Greater quickly.
```
##### Exemplo Ruim
```ruby
# i'm a long comment, you should've notice that my lenght is being
# greater quickly
```


#### Os comentários deve ser escritos em inglês.

#### Use comentários de bloco em vez de comentários de linha.

##### Exemplo Bom:
```ruby
# Aaaaa.
# Comment line.
# Another comment line.
```

##### Exemplo Ruim:
```ruby
"""
comment line
another comment line
"""
```










