# StockVision | Análise de estoque

Dashboard em Python para visualizar o saldo de produtos, o valor em estoque e os itens que precisam de reposição. A proposta aproxima meus estudos de dados de uma rotina que conheço pela experiência em logística: organizar informações para acompanhar a operação.

## O que o projeto faz

- Exibe quantidade de produtos, unidades, valor total e itens críticos.
- Filtra por categoria e busca pelo nome do produto.
- Compara quantidades, valores por categoria, entradas e saídas em gráficos.
- Destaca produtos com quantidade menor ou igual ao estoque mínimo.
- Sugere reposição até o dobro do mínimo cadastrado, por uma regra simples.
- Lê CSV ou Excel e exporta os dados filtrados em CSV.

## Executar localmente

Com Python 3 e Git instalados:

```bash
git clone https://github.com/Felipejanuario00/stockvision-dashboard.git
cd stockvision-dashboard
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Abra o endereço local informado pelo Streamlit. Sem enviar uma planilha, o aplicativo usa o arquivo `estoque.csv` do repositório.

## Formato da planilha

Use os nomes das colunas exatamente como abaixo. As colunas numéricas devem conter números, sem símbolos de moeda.

| Coluna | Conteúdo |
| --- | --- |
| Produto | Nome do produto |
| Categoria | Grupo do produto |
| Quantidade | Saldo atual |
| Estoque mínimo | Limite para sinalizar reposição |
| Preço unitário | Valor de uma unidade |
| Entradas | Quantidade de entradas informada |
| Saídas | Quantidade de saídas informada |

O valor em estoque é calculado por `Quantidade × Preço unitário`. Os indicadores e a exportação acompanham os filtros selecionados.

## Tecnologias e organização

Python, Pandas, Streamlit e Plotly.

- `app.py`: leitura, filtros, indicadores e interface.
- `estoque.csv`: base inicial para experimentar o dashboard.
- `requirements.txt`: dependências de execução.

## Escopo atual

É um projeto de análise de planilhas. Não registra movimentações em banco de dados nem atualiza automaticamente o saldo a partir de entradas e saídas. A sugestão de compra usa uma regra fixa, sem previsão de demanda. A validação atual verifica a presença das colunas; dados mal formatados ainda podem causar erros.

## Próximas melhorias

Validar tipos e valores da planilha, tratar arquivos inválidos e acrescentar testes das regras de estoque. Essas etapas ainda estão pendentes.
