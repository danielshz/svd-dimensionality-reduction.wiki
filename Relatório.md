# Introdução

O projeto consiste em aplicar os métodos de fatoração de matrizes Mínimos Quadrados Alternados e SVD em dados de votações da Organização das Nações Unidas (ONU), com o intuito de visualizar a proximidade dos países, podendo agrupá-los caso haja alguma divisão notória.

Desse modo, o principal tema desse trabalho é a redução de dimensionalidade que se trata da transformação de dados que se encontram num espaço dimensional alto para dados em dimensões mais baixas. Essas transformações são feitas, pois as representações em dimensões menores podem conter diversas propriedades e revelar informações significativas do dado original, que podem ser investigadas em processos de clusterização e visualização de dados que são viáveis devido à essa manipulação.

![Imagem1](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Imagem1.png)

***Imagem 1: Assembleia Geral das Nações Unidas localizada na sede da organização, em Nova Iorque***

## Principal Component Analysis (PCA)

O método de análise utilizado nesse trabalho tem como inspiração a técnica chamada de Análise de Componentes Principais ou *Principal Component Analysis* (PCA). Essa técnica bastante aplicada na estatística consiste na seleção de componentes principais (vetores) que servirão de base para os dados da matriz original; tais vetores são caracterizados por representarem melhor os dados de uma matriz e por corresponder às direções que apresentam maiores variações/crescimentos, i.e., estão associados aos maiores autovalores da matriz original.

## Singular Value Decomposition (SVD)

A decomposição em valores singulares ou *singular value decomposition* (SVD) é um método de fatoração de matrizes que retorna três matrizes $U\Sigma V^t = M$, sendo $U$ autovetores de $MM^t$, $V$ autovetores de $M^tM$ e $\Sigma$ raízes quadradas dos autovalores de $M^tM$ ou $MM^t$. A partir disso, o SVD costuma ser utilizado no PCA, pois fornece algo semelhante aos autovetores e autovalores de uma matriz mesmo que ela não seja quadrada. Nesse cenário, são selecionados vetores associados aos maiores valores singulares em $\Sigma$ e é feita uma aproximação da matriz original apenas com esses vetores (resolução de sistemas lineares), resultando numa redução de dimensionalidade.

## Alternating Least Squares (ALS)

Outra forma de selecionar algo semelhante aos componentes principais do PCA pode ser feita por meio do algoritmo iterativo chamado Mínimos Quadrados Alternados ou *Alternating Least Squares (ALS)* que fornece uma fatoração aproximada de uma matriz, retornando duas matrizes $B_{m\times r}C^t_{r \times n} = M_{m \times n}$ para $r$ sendo o “posto aproximado” enviado como entrada. Esses vetores retornados em $B$ são, por definição, os vetores que melhor aproximam as colunas da matriz $M$, de modo que $||BC^t - M||^2$ é o menor possível. Diante disso, a base aproximada será dada pelos vetores de $B$ (análogo aos componentes principais do PCA) e os dados a serem visualizados estarão em $C^t$, o que também resulta numa redução de dimensionalidade.

> 💡 Observação: o algoritmo ALS implementado não possui solução única, pois a escolha das matrizes iniciais $B$ e $C$ é feita aleatoriamente

# Dados

## Descrição dos dados originais

Os dados foram retirados do seguinte Dataverse da Universidade de Havard: [United Nations General Assembly Voting Data](https://dataverse.harvard.edu/dataset.xhtml?persistentId=hdl:1902.1/12379)

O arquivo analisado (UNVotes.csv) armazena dados das votações nominais da Assembleia Geral da ONU do ano de 1946 até o ano de 2022, contendo todas as primeiras 77 sessões estabelecidas nesse período.

As assembleias da ONU podem ser organizadas em sessões, nas quais são votadas resoluções sobre diversos temas, dentre eles desenvolvimento econômico, direitos humanos, guerras, etc. Dessa forma, o arquivo possui como principais informações — que caracterizam as votações — as variáveis que indicam a resolução votada, o país e seu respectivo voto. Isso posto. os valores dos votos possuem originalmente a seguinte configuração abaixo:

| Voto | Indicador númerico |
| --- | --- |
| Sim | 1 |
| Não | 2 |
| Abstenção | 3 |
| Ausência | 8 |
| Não era membro | 9 |

***Tabela 1: Indicadores numéricos dos votos (original)***

Repare que se trata de dados que representam mais de 76 anos de reuniões entre 53 países, na altura de sua fundação, e 193 estados-membros desde 2011, sendo que, nesse meio tempo, muitos países mudaram de nome ou mesmo não eram integrantes da organização. Nesse sentido, na base de dados foi feita uma série de adaptações, responsáveis por uniformizar e estruturar os dados, de forma que viabilizasse a utilização em diversas aplicações. Diante disso, além dos valores convencionais de Sim, Não e Abstenção, nas informações dos votos também há os indicadores de Ausência e Não era membro.

Outras adaptações também foram feitas nos nomes dos estados-membros, como por exemplo a União Soviética que não existe no arquivo, sendo sempre representada por Russian Federation desde 1946 até 2022.

## Modelagem

Na base de dados, a única mudança é feita durante a execução da aplicação e trata-se dos indicadores numéricos dos votos, com o objetivo de viabilizar uma visualização com maior ênfase nos votos Sim e Não, agrupando Abstenção, Ausência e Não era membro.

| Voto | Indicador numérico |
| --- | --- |
| Sim | 1 |
| Não | -1 |
| Abstenção | 0 |
| Ausência | 0 |
| Não era membro | 0 |

***Tabela 2: Indicadores numéricos dos votos (modificados)***

Após essa modificação, os dados são filtrados para a análise apenas dos países de interesse. Dessa forma, foram selecionados 20 países para análise, segue abaixo a lista de países:

### **Países analisados**

**Membros permanentes do conselho de segurança**

1. Estados Unidos (USA)
2. Reino unido (GBR)
3. França (FRA)
4. China (CHN)
5. Russia/União soviética (RUS)

**Latino-americanos**

1. Brasil (BRA)
2. Argentina (ARG)
3. Cuba (CUB)

**África**

1. Africa do Sul (ZAF)
2. Etiópia (ETH)

**Oriente médio**

1. Iraque (IRQ)
2. Arábia saudita (SAU)
3. Irã (IRN)

**Extremo oriente (Ásia)**

1. Coreia do sul (KOR)
2. Coreia do norte (PRK)
3. Japão (JPN)

**Subcontinente indiano**

1. Paquistão (PAK)
2. Índia (IND)

**Sudeste asiático**

1. Vietnam (VNM)
2. Indonésia (IDN)

![Imagem2](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Imagem2.gif)

***Imagem 2: Animação que mostra a linha do tempo do aumento dos estados-membros da ONU, de acordo com a própria.***

## Formato matricial

A matriz original $M_{r\times p}$ — para $r$ resoluções e $p = 20$ países — é fatorada em duas matrizes $B_{r \times s}C^t_{s \times p}$ usando ALS para $s = 2$, pois queremos visualizar os dados no $\mathbb{R} ^ 2$ com a matriz $C^t$. Em um exemplo, $M_{r \times p}$ é fatorada em $U \Sigma V^t$, nesse caso, são utilizados $w_1, w_2 \in U$ para resolver o sistema $W_{r \times s}D^t_{s \times p} = M$ — para $r$ resoluções, $p = 20$ países e $s = 2$ —, o que também nos fornece outra fatoração de $M$ e uma visualização em $\mathbb{R}^2$ com $D^t$. Essa segunda fatoração será utilizada para analisarmos uma possível diferença entre a abordagem do PCA com ALS e com SVD.

# Análise

## Introdução

No código fonte do projeto, há inúmeros casos de análise com recortes temporais — período da guerra fria e pós guerra fria — e categorização por temas votados, como questão palestina, armas nucleares, armas de fogo, colonialismo, direitos humanos e economia. No entanto, o foco aqui no relatório envolve apenas o cenário que contém **todas as votações de 1946 até 2022**.

Diante disso, será feita a análise da diferença entre a solução com SVD e ALS, incluindo erros em relação à matriz original e a visualização gráfica dos resultados. Além disso, serão analisados os possíveis grupos existentes entre os países — BRICS, G7, países desenvolvidos, em desenvolvimento e menos desenvolvidos — nesse conjunto de votações.

## Cálculo do erro

O cálculo do erro baseia-se na soma do quadrado de cada elemento de uma matriz, que é caracterizada por advir da diferença de duas outras matrizes, i.e., trata-se da **norma de Frobenius**.

Seja $M$ a matriz original e $BC \approx M$

Segundo a **norma de Frobenius**, a norma da matriz $M - BC$ é dada por

$$e = {||M - BC||}_F = {||A||}_F = \sqrt{\displaystyle\sum\_{i} \displaystyle\sum\_{j} {{a}\_{ij}}^2}$$

para $a_{ij}$ elemento da matriz $A$ pertencente à linha $i$ e à coluna $j$.

## Sobre a matriz

Os dados de todas as votações de 1946 até 2022, filtrando os países acima, gerou uma matriz $6731 \times 20$, ou seja, há no total 6731 votações e 20 países representados. Além disso, vale destacar que o posto encontrado para essa matriz foi 20, de modo que a redução de dimensão para posto 2 aproximado reduziu 18 dimensões da fatoração exata.

## Diferença entre SVD e ALS

### Erros

As bases encontradas pelos algoritmos são consideravelmente diferentes na maioria dos casos, inclusive em relação ao cosseno do ângulo entre elas que raramente mantém-se próximo de 1 ou -1. Por exemplo, considere os seguintes valores para o cosseno do ângulo e a distância entre os vetores $b_1, b_2 \in B$ e $w_1, w_2 \in W$ — também utilizados para o cálculo dos erros posteriormente:

- $\cos(b_1, w_1) = -0.7149091113258427$
- $dist(b_1, w_1) = 2150.327808489732$
- $\cos(b_2, w_2) = 0.31707283016805704$
- $dist(b_2, w_2) = 4076.490476228396$

Repare que a distância é grande devido ao fato do algoritmo ALS não retornar a base $B$ com vetores normalizados, enquanto que o SVD tem essa especificação na biblioteca LinearAlgebra do Julia. No entanto, essa condição não interfere significativamente no resultado final da redução de dimensionalidade no que se refere à visualização gráfica, além do fato do cosseno também não ser afetado por isso.

Apesar desses resultados, os erros apresentados pelas fatorações do SVD e do ALS foram aproximadamente iguais na maioria das situações. Esse fato mostra que ambas estratégias retornam bases que conseguem representar os dados de maneira consistente, só que de formas diferentes.

Podemos observar abaixo o gráfico de erros, calculados usando norma de Frobenius para a abordagem com ALS e SVD:

![Grafico1](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico1.png)

***Gráfico 1: Erro da redução de dimensionalidade para o caso 1946-2022 usando Mínimos Quadrados Alternados***

![Grafico2](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico2.png)

***Gráfico 2: Erro da redução de dimensionalidade para o caso 1946-2022 usando SVD e solução de sistemas lineares aproximados***

Como podemos observar, os gráficos são muito semelhantes, pois os erros foram muito próximos. Para ser mais preciso, tomemos como exemplo a aproximação para os postos 1, 2, 3, 4 e 5 em ambos métodos na tabela a seguir:

| Posto aproximado | ALS | SVD | Diferença |
| --- | --- | --- | --- |
| 1 | 194.04901107076327 | 194.04901107076333 | -0.00000000000006 |
| 2 | 155.8432924784359 | 155.84329247843598 | -0.00000000000008 |
| 3 | 142.03703100161798 | 142.03703092324366 | 0.00000007837432 |
| 4 | 128.80536051593117 | 128.80536051593117 | 0 |
| 5 | 120.76676646307985 | 120.76676646302789 | 0.00000000005196 |

***Tabela 3: Erro da redução de dimensionalidade para o caso 1946-2022***

Diante disso, podemos ver que a diferença entre os erros não é tão significativa, de forma que a escolha por um dos dois métodos não acarretaria num ganho de precisão expressivo nesse cenário com essa matriz.

### Visualização

Nos seguintes gráficos, temos no eixo horizontal o componente principal referente à primeira coluna da matriz de bases e no eixo vertical a segunda coluna.

![Grafico3](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico3.png)

***Gráfico 3: Visualização dos países em dimensão 2 usando Mínimos Quadrados Alternados***

![Grafico4](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico4.png)

***Gráfico 4: Visualização dos países em dimensão 2 usando SVD e aproximação com sistemas lineares***

Inicialmente, repare que o gráfico 4 está em uma escala bem maior e o gráfico 3 possui uma escala menor — da ordem de números fracionários — devido ao fato das bases presentes em $B$ armazenarem os valores multiplicadores ao invés da matriz $C$. Essa situação é análoga ao caso da fatoração $LU$ que pode possuir três matrizes $LDU$, ou apenas $LU$ com os multiplicadores da matriz $D$ sendo absorvidos pela matriz $L$ ou $U$.

Além disso, observe que os gráficos acima são diferentes em relação às posições dos países, porque foram utilizadas diferentes bases para representar a matriz original. No entanto, aqueles países que estão próximos no gráfico 3 também estão próximos no gráfico 4, de forma que ainda conseguimos observar a formação de alguns grupos comuns em ambas soluções.

### Interpretação

A partir dos gráficos 3 e 4 acima, podemos notar que, ao longo da existência da ONU, são formados 3 grandes grupos nas votações:

![Grafico5](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico5.png)

***Gráfico 5: Visualização dos países em dimensão 2 usando ALS com k-means para clusterização com k = 3***

O grupo 1 que contém Estados Unidos (USA), Reino Unido (GBR), França (FRA) e Japão (JPN), podendo também incorporar a Coreia do Sul (KOR); grupo 2 com Brasil (BRA), Argentina (ARG), África do Sul (ZAF) e Coreia do Sul (KOR); e grupo 3 com os demais países.

Caso levemos em consideração a classificação do FMI e da ONU sobre o grau de desenvolvimento dos países, temos que o grupo 1 possui apenas países considerados desenvolvidos e os demais grupos com países em desenvolvimento e menos desenvolvidos.

![Grafico6](https://github.com/danielShz/svd-dimensionality-reduction/blob/main/assets/Grafico6.png)

***Gráfico 6: Visualização dos países em dimensão 2 usando ALS com k-means para clusterização com k = 2***

Essa distribuição dos países pode ter ocorrido por diversas razões, que envolvem tanto particularidades dos dados analisados quanto aspectos do sistema político-organizacional da ONU. Nesse sentido, vale ressaltar que foram agregadas votações de diversos temas num espaço de tempo longo. Por conseguinte, alguns países que discordam em algumas questões acabaram ficando relativamente próximos no gráfico, como a Coreia do Sul e a Coreia do Norte.

Além disso, nem todos os países votam em todas as resoluções, fazendo com que não haja peso e poder de voto igualmente distribuídos entre todos os estados-membros analisados. Dessa forma, alguns países podem ter mais votos Sim com valor 1 devido também à presença constante nas votações, e outros com muitas ocorrências do valor 0, pois estavam ausentes na reunião por inúmeros motivos, dentre eles poder político e de influência que reduzem o espaço concedido na organização. A partir disso, esses gráficos podem não revelar a existência de grupos político-ideológicos com base exclusivamente no posicionamento dos países nas assembleias, mas podem refletir o desequilíbrio de poder existente nas Nações Unidas.

# Considerações finais

Com esse trabalho, percebeu-se que o método de redução de dimensionalidade com PCA é uma ferramenta interessante para análise de dados consideravelmente grandes, que geralmente estão representados em dimensões mais altas. Além disso, também foram investigadas as possíveis divergências nas diferentes formas de escolha de base para representar os dados, com Mínimos quadrados alternados e SVD, descobrindo que não teve diferenças consideráveis nas duas abordagens.

Por fim, concluiu-se que devemos nos atentar não só ao método empregado para a análise, mas também aos próprios dados utilizados. Nesse contexto, foi observado que alguns fatores como a falta de uniformização e distribuição desequilibrada dos elementos analisados podem, na prática, resultar na indevida aproximação ou afastamento alguns componentes. Como consequência, os resultados podem levar a algumas conclusões conceitualmente errôneas e equivocadas.

# Referências

- Voeten, Erik; Strezhnev, Anton; Bailey, Michael, 2009, "United Nations General Assembly Voting Data". Disponível em [https://dataverse.harvard.edu/dataset.xhtml?persistentId=hdl:1902.1/12379](https://dataverse.harvard.edu/dataset.xhtml?persistentId=hdl:1902.1/12379)
- Vishal Karda. PCA vs SVD Simplified. Disponível em [https://medium.com/@notsokarda/pca-vs-svd-simplified-32c5c753998](https://medium.com/@notsokarda/pca-vs-svd-simplified-32c5c753998)
- Wikipedia (Principal Component Analysis). Disponível em [https://en.wikipedia.org/wiki/Principal_component_analysis](https://en.wikipedia.org/wiki/Principal_component_analysis)
- Wikipedia (Dimensionality Reduction). Disponível em [https://en.wikipedia.org/wiki/Dimensionality_reduction](https://en.wikipedia.org/wiki/Dimensionality_reduction)
- Wikipedia (Developed Country). Disponível em [https://en.wikipedia.org/wiki/Developed_country](https://en.wikipedia.org/wiki/Developed_country)
- Wikipedia (United Nations). Disponível em [https://en.wikipedia.org/wiki/United_Nations](https://en.wikipedia.org/wiki/United_Nations)
- International Monetary Fund. (2023). World Economic Outlook Database. Disponível em [https://www.imf.org/en/Publications/WEO/weo-database/2023/April/groups-and-aggregates](https://www.imf.org/en/Publications/WEO/weo-database/2023/April/groups-and-aggregates)