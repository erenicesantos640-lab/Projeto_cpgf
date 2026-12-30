# Transparência no Cartão Corporativo do Governo Federal (2025)

**Autor(a):** Erenice Cristina dos Santos Silva · **Turma:** T09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

 Este projeto analisa os gastos do Cartão de Pagamento do Governo Federal (CPGF) no ano de 2025. Os dados foram baixados do Portal da Transparência, carregados em um banco de dados MySQL e organizados nas camadas Raw, Silver e Gold. No final, foram gerados gráficos e uma análise dos principais gastos, dos órgãos que mais gastaram e dos favorecidos que mais receberam.

## 2. Tecnologias e técnicas

| Tecnologia | Para que usei |
|---|---|
| Python | Linguagem principal do projeto, nos scripts e no notebook |
| pandas | Ler, limpar e transformar os dados |
| gdown | Baixar o arquivo de dados do Google Drive |
| MySQL | Banco de dados onde as tabelas ficaram guardadas |
| SQL | Criar as tabelas, inserir os dados e fazer as consultas |
| matplotlib e seaborn | Fazer os gráficos da análise |
| MySQL Workbench | Desenhar o DER pelo Reverse Engineer |
| Git e GitHub | Versionar o projeto e publicar o repositório |

## 3. Arquitetura do pipeline

O dado começa no Google Drive, de onde o script `scripts/1_extrair.py` baixa o arquivo CSV do CPGF usando o gdown. Depois ele é carregado do jeito que veio na tabela `raw_cpgf`, que é a camada Raw, ou seja, o dado bruto, sem limpeza.

Na camada Silver, o script `scripts/2_transformar.py` limpa e organiza os dados: trata os valores, as datas e os textos, e separa tudo em 4 tabelas relacionadas: `silver_orgao`, `silver_unidade_gestora`, `silver_favorecido` e `silver_transacao`.

Na camada Gold, os dados já estão prontos para análise. A tabela `gold_gasto_orgao_mes` traz o gasto somado por órgão e por mês, e as views `vw_transacoes_detalhadas` e `vw_gold_gasto_orgao_mes` facilitam as consultas. É dessa camada que saem os gráficos e as conclusões do notebook `3_analise.ipynb`.

## 4. Diagrama Entidade-Relacionamento (DER)

![DER do banco cpgf](docs/der.png)
A camada Silver tem 4 tabelas. A `silver_orgao´ guarda os órgãos, com `cod_orgao` como chave primária (PK). A `silver_unidade_gestora` guarda as unidades gestoras, com `cod_ug` como PK e `cod_orgao` como chave estrangeira (FK), porque cada unidade pertence a um órgão. A `silver_favorecido` guarda quem recebeu o pagamento, com `id_favorecido` como PK. A `silver_transacao` é a tabela principal, com `id_transacao` como PK e três FKs: `cod_orgao`, `cod_ug` e `id_favorecido`.

Os relacionamentos são todos 1:N: um órgão tem várias unidades gestoras e várias transações, uma unidade gestora tem várias transações, e um favorecido pode aparecer em várias transações.

Órgão e favorecido têm uma relação N:N, porque um órgão paga vários favorecidos e um mesmo favorecido pode receber de vários órgãos. Essa relação não é ligada direto: ela é resolvida pela `silver_transacao`, já que cada transação liga um órgão a um favorecido em uma compra específica, com data e valor.


## 5. Como executar

1. Clone o repositório e abra a pasta do projeto no VS Code.
2. Instale as bibliotecas com `pip install -r requirements.txt`.
3. Tenha o MySQL instalado e rodando, e ajuste o usuário e a senha da conexão no arquivo `scripts/config.py`.
4. Rode o script SQL `sql/0_criar_banco.sql` para criar o banco `cpgf` e as tabelas.
5. Rode `python scripts/1_extrair.py` para baixar os dados de 2025 e carregar a camada Raw.
6. Rode `python scripts/2_transformar.py` para limpar os dados e preencher as camadas Silver e Gold.
7. Abra o notebook `notebooks/3_analise.ipynb` e rode as células na ordem para gerar os gráficos e ver as conclusões.

## 6. Principais insights

- **O sigilo esconde R$ 50,6 milhões:** são 38.663 transações sigilosas, 41% de todo o valor gasto em 2025, sem data, favorecido ou portador identificados (pergunta I5).
- **Transação sigilosa custa mais que o dobro:** o valor médio sigiloso é R$ 1.308, contra R$ 586 das transações públicas (pergunta I5).
- **O sigilo é concentrado:** 76,8% das transações do Ministério da Justiça e Segurança Pública são sigilosas, e na Presidência da República são 89,3% (pergunta I5).
- **Recomendação:** publicar, mesmo nas transações sigilosas, dados agregados por órgão e mês, com quantidade e valor total, para acompanhar a evolução do gasto sem expor operações sensíveis.
- **Limitação da base:** não é possível auditar os gastos sigilosos, porque neles faltam data, favorecido, portador e tipo da transação. Mesmo nas públicas, parte das transações não tem favorecido identificado.

Os gráficos que sustentam esses achados estão na pasta `graficos`.

## 7. Transparência: o que dá e o que não dá para fiscalizar

Dá para fiscalizar bem os gastos públicos identificados: neles aparecem órgão, portador, favorecido, data e valor, o que permitiu responder às perguntas deste projeto. O que não dá para fiscalizar é a parte sigilosa, que não é pequena: são R$ 50,6 milhões, 41% do total de 2025, em 38.663 transações sem data, favorecido ou portador, com valor médio de R$ 1.308, mais que o dobro dos R$ 586 das públicas. Como o sigilo se concentra em poucos órgãos, como Presidência da República (89,3% das transações) e Ministério da Justiça e Segurança Pública (76,8%), meu parecer é que a transparência atual é parcial: o cidadão enxerga a maioria das transações, mas não a maior fatia do dinheiro.

## 8. Limitações e melhorias futuras

- **Sigilo:** nas transações sigilosas faltam data, favorecido, portador e tipo, então não dá para saber quem gastou, onde nem quando.
- **Favorecido em branco:** parte das transações públicas também não tem favorecido identificado, o que limita a análise de fornecedores.
- **Um ano só:** a análise cobre 2025, então não dá para dizer se o gasto está crescendo ou caindo ao longo dos anos.
- **Com mais tempo:** eu compararia vários anos, cruzaria os favorecidos com o CNPJ para ver o ramo das empresas e acompanharia a evolução mensal do sigilo por órgão.