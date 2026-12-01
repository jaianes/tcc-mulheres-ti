# Mulheres na Tecnologia da Informação: uma análise de perfil profissional, cargos e remuneração no mercado brasileiro

Repositório do Trabalho de Conclusão de Curso de **Jaiane Gonçalves de Sousa**, do curso de Análise e Desenvolvimento de Sistemas do Instituto Federal do Norte de Minas Gerais (IFNMG), Campus Almenara, 2026.

- Orientadora: Profª Suzana Viana Mota
- Coorientador: Prof. Alan Teixeira de Oliveira

## Sobre o trabalho

A pesquisa é aplicada, descritiva e quantitativa, com dados secundários. Ela analisa a participação das mulheres na área de TI, os cargos que ocupam e a remuneração, de 2021 a 2025, e compara a área de dados com a TI em geral. A lacuna salarial entre homens e mulheres foi calculada com valores corrigidos pelo IPCA, e a incerteza foi estimada por bootstrap.

## Fontes de dados

| Fonte | Abrangência | Participantes por edição (2021 a 2025) | Forma de acesso |
|---|---|---|---|
| Pesquisa Salarial de Programadores, do Código Fonte TV (CFTV) | TI em geral | 11.441; 11.521; 17.818; 15.049; 12.510 | Somente painéis com gráficos, que mostram o número de pessoas de cada faixa salarial. Não há microdados. |
| State of Data Brazil (SoD), da Data Hackers | Área de dados e IA | 2.645; 4.271; 5.293; 5.217; 3.495 | Arquivos CSV no Kaggle |

Os arquivos CSV do SoD **não estão neste repositório**. Para repetir a análise, é preciso baixá-los no Kaggle (ver "Como executar").

## Conteúdo do repositório

```
ANALISE_DADOS.ipynb        notebook com toda a análise (Python, Google Colab)
Rastreabilidade_CFTV.xlsx  planilha com os 51 painéis do CFTV consultados
figura*.png                figuras da monografia (figura01 a figura10; a figura 2 tem duas partes, 02a e 02b)
README.md                  este arquivo
```

## Organização do notebook

- **Parte 1, State of Data Brazil:** carga das cinco edições, padronização das colunas, agrupamento dos cargos, conversão das faixas salariais, gráficos de cada edição, resumo comparativo e bootstrap da lacuna salarial e da sua variação entre 2021 e 2025.
- **Parte 2, Código Fonte TV:** dados registrados dos painéis (participantes, percentuais e número de pessoas por faixa salarial e gênero), remuneração por gênero e recorte por área de atuação (2023 a 2025).
- **Parte 3, comparação entre as fontes:** percentual de mulheres, lacuna salarial, correção pelo IPCA e distribuição por faixa salarial (Figuras 9 e 10).

## Como executar

1. Baixar no Kaggle as cinco edições do State of Data Brazil (2021 a 2025).
2. Salvar os arquivos no Google Drive, na pasta `MyDrive/TCC/dados/`, com os nomes `Dados_2021.csv`, `Dados_2022.csv`, `Dados_2023.csv`, `Dados_2024.csv` e `Dados_2025.csv`.
3. Abrir o `ANALISE_DADOS.ipynb` no Google Colab.
4. No menu "Ambiente de execução", escolher "Reiniciar sessão e executar tudo". Na primeira execução, o Colab pede permissão para acessar o Drive.

O notebook usa Python, com as bibliotecas Pandas, NumPy e Matplotlib. As duas primeiras células montam o Drive e definem o padrão dos gráficos (220 dpi, fundo branco e vírgula como separador decimal). A semente do bootstrap é fixa (42), então os resultados saem iguais em toda execução.

## Resumo do método

- **Faixas salariais:** cada faixa foi convertida no seu ponto médio. No SoD, a faixa aberta "Acima de R$ 40.001" recebeu R$ 45.000. No CFTV, as faixas acima de R$ 20.000 foram somadas em uma só, com valor de R$ 25.000.
- **Lacuna salarial:** (média dos homens − média das mulheres) ÷ média dos homens × 100.
- **Bootstrap:** intervalo de confiança de 95%, com 5.000 sorteios no SoD e 3.000 no CFTV. Nas áreas do CFTV, só entraram as que têm pelo menos 100 mulheres.
- **IPCA:** série 433 do SGS do Banco Central, com data-base em dezembro de 2025. A referência de cada edição é o mês central da coleta. No SoD, novembro de cada ano. No CFTV, novembro de 2020, janeiro de 2022, março de 2023, abril de 2024 e maio de 2025.
- **Dados do CFTV:** foram usados os números que o painel mostra ao passar o mouse sobre cada barra do gráfico (número de pessoas por faixa salarial e gênero), além do total de participantes e dos percentuais por gênero. A planilha `Rastreabilidade_CFTV.xlsx` registra, para cada painel, o endereço, o número de participantes, os percentuais por gênero, o número de pessoas por faixa salarial e gênero, a data de acesso (30/11/2026) e a forma de obtenção.

## Limitações

- As respostas das duas pesquisas são voluntárias. As amostras não são probabilísticas, e os resultados descrevem apenas quem respondeu.
- O CFTV não divulga os microdados; foram usados os números agregados que o painel mostra.
- O SoD cobre só a área de dados, e o CFTV cobre a TI em geral. Por isso, a comparação entre as duas pesquisas é descritiva, sem testes estatísticos entre elas.
- A edição de 2025 do SoD tem 3.495 registros no arquivo, e o relatório cita mais de 3,2 mil profissionais. Como a fonte não explica a diferença, todos os registros foram mantidos.

## Como citar

SOUSA, Jaiane Gonçalves de. **Mulheres na Tecnologia da Informação: uma análise de perfil profissional, cargos e remuneração no mercado brasileiro**. 2026. Trabalho de Conclusão de Curso (Análise e Desenvolvimento de Sistemas) — Instituto Federal do Norte de Minas Gerais, Campus Almenara, 2026.
