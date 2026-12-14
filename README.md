# Análise Exploratória do Perfil Profissional e da Remuneração dos Desenvolvedores de Software no Brasil

Projeto individual de **Kelvin Cristiano Marques de Lima** para a disciplina Análise e Ciência de Dados da Especialização em Ciência de Dados do Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte (IFRN), com o professor Plácido Antônio de Souza Neto. Atividade da Aula 13 e avaliação da Unidade 3.

O notebook, os resultados e o histórico do projeto estão no GitHub. [Repositório do projeto](https://github.com/iKelvinDev/stackoverflow-survey-brasil).

O objetivo é descrever o perfil dos respondentes residentes no Brasil e explorar as associações entre experiência, formação, modalidade de trabalho, remuneração e satisfação. A escolha do tema parte da formação e da experiência profissional do autor em desenvolvimento de software.

## Perguntas norteadoras

1. Qual é a relação entre os anos de programação profissional e a remuneração anual?
2. Como a remuneração anual varia segundo o maior nível de formação concluído?
3. Que diferenças de remuneração e satisfação aparecem entre as modalidades remota, híbrida e presencial?
4. Quais categorias de linguagens de programação, script e marcação são mais usadas?

## Dados e metodologia

O Stack Overflow Developer Survey 2024 foi realizado entre 19 de maio e 20 de junho de 2024. O CSV oficial contém **65.437 respostas, 114 colunas e 185 países informados**. O filtro `Country == "Brazil"` retorna **1.375 respostas**. O painel publicado indica 1.363 para o Brasil, uma diferença de 12 em relação ao arquivo. As análises e o CSV derivado usam o recorte reproduzível do arquivo. [Metodologia](https://survey.stackoverflow.co/2024/methodology) · [Perfil dos respondentes](https://survey.stackoverflow.co/2024/developer-profile#geography) · [Arquivo oficial de 2024](https://github.com/StackExchange/Survey/tree/main/packages/archive/2024).

O notebook diagnostica marcadores de ausência, duplicidades, domínios, inconsistências e extremos. Os valores ausentes foram mantidos, as faixas abertas de experiência receberam aproximações explícitas e os valores extremos de remuneração foram preservados. Das 1.375 respostas brasileiras, 1.137 são de pessoas que se declararam desenvolvedoras profissionais em `MainBranch`. As análises de experiência, remuneração e satisfação operam sobre os profissionais com respostas válidas para cada variável. A análise de linguagens abrange todos os perfis que responderam à pergunta. O estudo usa medianas, quartis, correlação de Spearman e uma comparação de sensibilidade aos extremos de remuneração.

**Ferramentas** · Python 3.15.3, Pandas, NumPy, Matplotlib, Seaborn e Jupyter. As versões testadas das dependências estão em [requirements.txt](requirements.txt).

## Resultados

| Tema | Resultado no recorte analisado |
|---|---|
| Distribuição da remuneração | Mediana de **US$ 24.094 por ano** e média de **US$ 52.753** entre 632 profissionais. Ao retirar três valores acima de US$ 1 milhão para a análise de sensibilidade, a média passa para US$ 36.164 e a mediana, para US$ 23.553. |
| Experiência | **ρ de Spearman de 0,551** em 622 pares. A mediana passa de US$ 6.714 abaixo de 3 anos (81 respostas) para US$ 39.162 a partir de 11 anos (209). |
| Formação | Medianas de **US$ 36.365** para mestrado ou equivalente (98 respostas) e **US$ 24.933** para bacharelado ou equivalente (324). |
| Modalidade | Medianas de **US$ 27.973** no remoto (400), **US$ 20.514** no híbrido (143) e **US$ 12.122** no presencial (89). A satisfação mediana foi **8/10** no remoto (478) e **7/10** no híbrido (176) e no presencial (94). |
| Linguagens | **JavaScript (69,6%)**, **SQL (58,7%)** e **HTML/CSS (54,7%)** lideraram entre 1.340 respondentes. Era possível selecionar várias opções. |

![Dispersão de experiência e remuneração anual, com coeficiente de Spearman de 0,55](figuras/03_experiencia_remuneracao.png)

![Medianas e quartis de remuneração e satisfação, com os tamanhos dos grupos por modalidade](figuras/07_remuneracao_satisfacao_modalidade.png)

A remuneração é o total anual autodeclarado antes de impostos e deduções, com salário, bônus e benefícios, convertido para USD pelo Stack Overflow. As figuras usam dados do Stack Overflow Developer Survey 2024, da Stack Exchange, Inc. [Pesquisa](https://survey.stackoverflow.co/2024/) · [Licença ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

## Reprodução

1. Baixe os dois CSVs oficiais e salve-os em `dados/` com os nomes indicados no [guia de dados](dados/README.md). O CSV de respostas tem 159,5 MB e fica localmente para execução.
2. Instale o [Python 3.15.3](https://www.python.org/downloads/release/python-3153/). Se você usa o gerenciador oficial do Python no Windows, execute `pymanager install 3.15.3`. Na raiz do projeto, confirme a versão e crie um ambiente virtual novo no PowerShell.

   ```powershell
   py -3.15 --version
   py -3.15 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

3. No VS Code, com as extensões Python e Jupyter, abra [o notebook](ProjetoAED_KelvinCristianoMarquesDeLima.ipynb), selecione o kernel da `.venv` e execute todas as células a partir de um kernel novo. Para executar e gravar as saídas pelo PowerShell, a partir da raiz do projeto, use os comandos abaixo.

   ```powershell
   .\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name python3 --display-name "Python 3.15 (.venv)"
   .\.venv\Scripts\jupyter-execute.exe --inplace --timeout=180 ProjetoAED_KelvinCristianoMarquesDeLima.ipynb
   ```

| Caminho | Conteúdo |
|---|---|
| `ProjetoAED_KelvinCristianoMarquesDeLima.ipynb` | Análise executada, tabelas, figuras e interpretações |
| `dados/README.md` | Download, nomes locais e SHA-256 dos dados originais |
| `saida/dataset_limpo.csv` | Base brasileira, com 1.375 respostas e 16 colunas |
| `saida/dicionario_dados.csv` | Descrição das variáveis exportadas |
| `saida/README.md` | Atribuição e licença do recorte derivado |
| `figuras/` | Sete gráficos em PNG |
| `requirements.txt` | Dependências com versões testadas |

## Limitações

A participação voluntária e o recrutamento nos canais da plataforma limitam a generalização para todos os desenvolvedores do Brasil. Cerca de 44% dos profissionais brasileiros ficaram sem remuneração convertida no CSV. A cobertura varia entre as perguntas e alguns grupos, como título profissional ou doutorado, têm poucas respostas válidas. Os valores são autodeclarados e usam o câmbio de 11 de junho de 2024. Diferenças entre os grupos podem refletir a composição por experiência, área e tipo de vínculo. A pesquisa retrata um único período.

## Licença e atribuição dos dados

Fonte dos dados originários e derivados — **Stack Overflow Developer Survey 2024, Stack Exchange, Inc.** A licença ODbL 1.0 aplica-se à base, e a DbCL 1.0 aplica-se ao conteúdo. Ao redistribuir a base derivada, mantenha a atribuição e a ODbL 1.0. Quando compartilhar publicamente gráficos, associe o aviso de fonte e dê acesso à base derivada ou às alterações que permitem reproduzi-la. O CSV derivado está disponível em formato aberto. As condições desta seção dizem respeito aos dados. [Página oficial de dados](https://survey.stackoverflow.co/) · [Base derivada](saida/dataset_limpo.csv) · [Aviso de atribuição](saida/README.md) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
