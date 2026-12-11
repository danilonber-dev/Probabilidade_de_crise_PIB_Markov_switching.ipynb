# Probabilidade de crise no PIB brasileiro com Markov-switching autoregression

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/danilonber-dev/probabilidade-crise-pib-markov-switching/blob/main/Probabilidade_de_crise_PIB_Markov_switching_v2.ipynb)

Projeto aberto para estimar, em Python, a **probabilidade (de 0 a 1) de a economia brasileira estar em um regime de crise** a cada trimestre, usando o crescimento do PIB real e um modelo autorregressivo com troca de regimes de Markov, adaptado do exemplo de Hamilton (1989) da documentação do `statsmodels`.

**Este é um projeto em construção e a colaboração é bem-vinda.** Veja a seção [Como contribuir](#como-contribuir).

## Ideia central

O modelo supõe que o crescimento do PIB alterna entre dois regimes não observáveis: um de crescimento normal e outro de crescimento baixo ou negativo, que chamamos de "crise". Para cada trimestre, ele estima três tipos de probabilidade:

| Tipo | Informação usada | Uso |
|---|---|---|
| **Filtrada** | dados até o trimestre *t* | leitura em tempo real |
| **Suavizada** | amostra completa | análise do passado |
| **Projetada** | última probabilidade filtrada e matriz de transição | probabilidade de crise nos próximos trimestres |

> "Crise", aqui, é um **regime estatístico de baixo crescimento**. Ele não coincide necessariamente com a datação oficial de recessões do CODACE/FGV IBRE.

## Status atual

Em desenvolvimento. A primeira estimativa (dois regimes, só a média mudando) apresentou probabilidades de crise **quase constantes**, ou seja, não separou bem os regimes. A versão v2 do notebook traz um diagnóstico dessa falha e especificações alternativas (variância que muda entre regimes, ordens diferentes e amostra até 2019, sem a pandemia). Os resultados ainda estão em avaliação.

## O que há no notebook

1. Download do PIB real trimestral na API do Banco Central (SGS), com opção de upload de CSV.
2. Cálculo do crescimento trimestral em log.
3. Estimação do `MarkovAutoregression` com dois regimes.
4. Probabilidades filtrada e suavizada de crise, com gráficos.
5. Resumo da probabilidade por período (função `prob_periodo`).
6. Projeção da probabilidade de crise para os próximos trimestres.
7. Diagnóstico da estimação e comparação de especificações (ordem, variância, amostra).
8. Comparação com as recessões do CODACE/FGV.

## Como executar

1. Clique no botão **Abrir no Colab** no topo desta página (ou abra o arquivo `.ipynb` no Google Colab).
2. No menu, escolha **Ambiente de execução → Executar tudo**.
3. Se a API do Banco Central falhar, envie um CSV com as colunas `data` (dd/mm/aaaa) e `valor` quando o notebook pedir.

Não é preciso instalar nada: o Colab já inclui `numpy`, `pandas`, `matplotlib`, `requests` e `statsmodels`.

## Dados

- **PIB real trimestral (índice com ajuste sazonal):** Banco Central do Brasil, SGS, série **22109**. *Confirme o código no site do BCB antes de usar os resultados em algo oficial.*
- **Datação de recessões:** CODACE/FGV IBRE (tabela oficial, a ser preenchida manualmente na célula de comparação).

## Como contribuir

Qualquer pessoa pode ajudar a modelar, ajustar e revisar o código. Algumas ideias:

- [ ] Rodar o notebook e relatar erros ou avisos de convergência (abra uma *issue*).
- [ ] Testar especificações: ordem do AR, variância variável, três regimes, outras amostras.
- [ ] Incluir **probabilidades de transição variáveis no tempo** (Filardo, 1994) com indicadores antecedentes.
- [ ] Usar séries mensais (IBC-Br, SGS 24364) ou crescimento acumulado em quatro trimestres.
- [ ] Completar a tabela de recessões do CODACE e medir acertos e alarmes falsos.
- [ ] Criar uma versão em **R** (por exemplo, com o pacote `MSTest`) para conferir a robustez.
- [ ] Avaliar o desempenho *out-of-sample* (estimar até certa data e testar depois).
- [ ] Melhorar a documentação, os gráficos e a organização do código.

**Como participar**

1. Abra uma **issue** para relatar um problema ou propor uma ideia.
2. Para mudar o código: faça um *fork*, crie um branch, edite o notebook e envie um **pull request** explicando o que mudou e por quê.
3. Descreva sempre a especificação testada (ordem, variância, amostra) e os resultados, mesmo quando negativos. Resultados que não funcionaram também são informativos.

Seja respeitoso e construtivo nas discussões.

## Limitações

- A amostra do PIB trimestral é pequena, e as estimativas dos regimes podem ser instáveis e depender dos valores iniciais.
- A pandemia (2020T2) é um valor extremo que pode distorcer as estimativas.
- A projeção reflete apenas a persistência dos regimes estimada no passado e não incorpora choques futuros nem outras variáveis.
- A probabilidade suavizada usa dados futuros e não serve como alerta em tempo real.
- Este projeto tem finalidade educacional e de pesquisa, e **não constitui recomendação de investimento ou previsão oficial**.

## Referências

- Hamilton, J. D. (1989). A new approach to the economic analysis of nonstationary time series and the business cycle. *Econometrica*, 57(2), 357–384.
- Filardo, A. J. (1994). Business-cycle phases and their transitional dynamics. *Journal of Business & Economic Statistics*, 12(3), 299–308.
- Documentação do `statsmodels`: *Markov switching autoregression models*.
- Chad Fulton, notebook *markov_autoregression* (`tsa-notebooks`).
- CODACE/FGV IBRE: Comitê de Datação de Ciclos Econômicos.

## Autor

Danilo Silva ([@danilonber-dev](https://github.com/danilonber-dev)), estudante de Ciências Econômicas na UNESP.

## Licença

Sugestão: licença MIT (adicione um arquivo `LICENSE` ao repositório) para permitir o uso e a modificação do código por outras pessoas.
