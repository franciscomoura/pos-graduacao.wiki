## MapReduce
Trabalho desenvolvido na atividade aberta da disciplina. 

##### Faça o download dos arquivos para análise - [Arquivo](https://github.com/franciscomoura/pos-graduacao/blob/master/07-arquitetura-de-dados-SGBD-NoSQL/atividade-aberta/Trab2.3.zip). 
##### Cada arquivo nesse diretório possui a seguinte estrutura: 

`journals/cl/SantoNR90:::Michele Di Santo::Libero Nigro::Wilma Russo:::Programmer-Defined Control Abstractions in Modula-2.` 

que representa informações bibliográficas sobre publicações.

Cada uma das linhas pode ser entendida como: 
* Informação bibliográfica
* Autores separados por `'::'` 
* Título da obra 

`paper-id:::author1::author2::.... ::authorN:::title`

##### Atividade
A tarefa é fazer o cálculo de quantas vezes cada termo (no título da obra) acontece por autor. Por exemplo, para o autor `'Alberto Pettorossi'` os seguinte termos acontecem (considerando todos os documentos): `program:3, transformation:2, transforming:2, using:2, programs:2, and logic:2`.

Observe os seguintes itens:

* O separador de campos é `“:::”` e separador de autores é `“::”`;
* Cada autor pode ter escrito múltiplas obras, que por sua vez podem estar em vários arquivos; 
* Existe uma lista de palavras que não serão consideradas. Utilize o arquivo `stopword.py` do exercício prático: exclua todas estas palavras para os autores;
* Se possível, faça aexclusão de pontuações também, de forma que a palavra `logic` e `logic.` sejam tratadas como se fossem uma única palavra;

##### Responda: 
quais são as duas palavras que mais acontecem para os seguintes autores: 
* `“Grzegorz Rozenberg”`; 
* `“Philip S. Yu”`?

##### Desenvolvimento
1. É utilizada a implementação Python do framework de computação distribuída MapReduce mincemeat para a execução do programa map/reduce em paralelo.

##### Créditos
1. Este trabalho foi desenvolvido baseado na publicação do Dr. Gautam Shroff, em página web, disponível em [- web page lai18- ](http://www.lai18.com/content/1673980.html), acessado em 07 de abril de 2016.

1. Implentação Python do framework de computação distribuída MapReduce, disponível no github, acessada em 07 de abril de 2016 - [mincemeat](https://github.com/michaelfairley/mincemeatpy)

1. Implementação Python de stop words disponível em [stopwords.py](http://spark-public.s3.amazonaws.com/bigdata/Assignment%20Data/stopwords.py), acessado em 01 de abril de 2016.