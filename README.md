# Dashboard de RH - Power BI

Este projeto foi criado para acompanhar indicadores de Recursos Humanos no Power BI, usando uma base em Excel com informações de funcionários, cargos, áreas, cidades, datas de contratação, datas de demissão, salários, horas extras e avaliação dos funcionários.

A principal ideia do dashboard é transformar uma base de colaboradores em uma visualização mais clara para análise de pessoas, permitindo acompanhar contratações, desligamentos, funcionários ativos, turnover e distribuição da equipe por gênero, cidade, área e cargo.

## Demonstração do dashboard

![Dashboard de RH](Dashboard%20RH%20final.png)

## Base utilizada

A base original está no arquivo `BaseFuncionarios.xlsx` e possui as seguintes informações:

- ID do funcionário;
- nome do funcionário;
- gênero;
- cidade;
- data de contratação;
- data de demissão;
- salário;
- cargo;
- área;
- horas extras;
- avaliação do funcionário.

Essas colunas foram usadas para montar indicadores de quadro de funcionários, movimentação da equipe e distribuição dos colaboradores em diferentes categorias.

## Passo a passo da criação

1. Abri a planilha no Power BI Desktop.
2. Usei o Power Query para conferir os tipos de dados, como datas, textos e números.
3. Organizei os campos de funcionário, gênero, cidade, contratação, demissão, cargo e área.
4. Criei os indicadores principais do dashboard:
   - total de contratações;
   - funcionários ativos;
   - demissões;
   - percentual de turnover;
   - distribuição por gênero.
5. Montei gráficos para analisar funcionários por cidade.
6. Criei uma visualização hierárquica para acompanhar a distribuição por área e cargo.
7. Adicionei filtros para facilitar a análise por área e cargo.
8. Finalizei o visual usando o fundo personalizado `Fundo.png`.

## O que o dashboard permite analisar

Com o dashboard final, é possível acompanhar:

- total de funcionários contratados;
- quantidade de funcionários ativos;
- quantidade de demissões;
- percentual de turnover;
- distribuição de funcionários por gênero;
- concentração de funcionários por cidade;
- distribuição por área;
- distribuição por cargo;
- relação entre áreas e cargos dentro da empresa.

Esse tipo de análise ajuda a transformar uma planilha de RH em uma visão mais objetiva para apoiar decisões sobre quadro de funcionários, movimentações internas e acompanhamento de indicadores de pessoas.

## Ferramentas utilizadas

- Power BI Desktop
- Power Query
- Excel
- GitHub

## Arquivos do projeto

- `Dashboard RH.pbix`: arquivo principal do Power BI com o dashboard final.
- `BaseFuncionarios.xlsx`: planilha usada como base de dados.
- `Dashboard RH final.png`: imagem de demonstração do dashboard.
- `Fundo.png`: imagem de fundo utilizada no dashboard.

## Como visualizar

1. Baixe este repositório.
2. Abra o arquivo `Dashboard RH.pbix` no Power BI Desktop.
3. Se o Power BI pedir, atualize o caminho da base para o arquivo `BaseFuncionarios.xlsx`.
4. Use os filtros do dashboard para analisar os dados por área e cargo.

## O que aprendi com esse projeto

Esse projeto me ajudou a praticar a criação de um dashboard de Recursos Humanos no Power BI, conectando uma base em Excel a uma visualização mais estratégica.

Também foi uma forma de reforçar como indicadores de pessoas podem ser apresentados de maneira simples e visual, facilitando a leitura de informações como quadro ativo, demissões, turnover e distribuição dos colaboradores.

---

Projeto desenvolvido para meu portfólio de análise de dados.
