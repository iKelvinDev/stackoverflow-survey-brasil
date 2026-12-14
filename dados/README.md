# Dados originais

O [arquivo oficial de 2024](https://github.com/StackExchange/Survey/tree/main/packages/archive/2024) disponibiliza `results.csv` e `schema.csv` via Git LFS. Os comandos abaixo baixam os CSVs completos para os nomes esperados pelo notebook. Execute no PowerShell, na raiz do projeto.

```powershell
curl.exe --fail --location --output dados/survey_results_public.csv "https://media.githubusercontent.com/media/StackExchange/Survey/main/packages/archive/2024/results.csv"
curl.exe --fail --location --output dados/survey_results_schema.csv "https://media.githubusercontent.com/media/StackExchange/Survey/main/packages/archive/2024/schema.csv"
Get-FileHash dados/survey_results_public.csv, dados/survey_results_schema.csv -Algorithm SHA256
```

Também é possível abrir os arquivos no repositório oficial, baixar cada um pelo botão de download e salvá-los com os nomes abaixo. Os links diretos retornam os dados completos, inclusive quando a visualização do GitHub mostra apenas o ponteiro Git LFS.

| Arquivo local | Bytes | SHA-256 |
|---|---:|---|
| `survey_results_public.csv` | 159.525.875 | `7f2c2dbf6989d00b80a7351de4bb3af4b52b21cc52d5c947891bbc4f4e5cbe49` |
| `survey_results_schema.csv` | 12.503 | `d9c03fd43949dd9b0fea4847894c4011a6fe3c4390d5d8c48e078a8bfe623833` |

A base de respostas ultrapassa o limite de 20 MB da entrega. O pacote inclui este guia, e os CSVs originais ficam nesta pasta apenas para execução local.

Fonte e atribuição dos dados — Stack Overflow Developer Survey 2024, Stack Exchange, Inc. A página de dados indica ODbL 1.0 para a base e DbCL 1.0 para o conteúdo. [Pesquisa](https://survey.stackoverflow.co/2024/) · [Página de dados](https://survey.stackoverflow.co/) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
