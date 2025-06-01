Como explicado na [parte técnica](https://github.com/leomontenegro6/mmbn-bg-graphic-unpacker?tab=readme-ov-file#parte-t%C3%A9cnica), cada cabeçalho é composto de 3 DWORDs (9 bytes). Cada DWORD corresponde a uma informação específica de cada um de seus 3 gráficos internos.

A tabela abaixo mostra um exemplo:

|Nº do Gráfico | Tamanho do Arquivo | Ponteiros p/ Gráficos¹ | Tamanho do Mapa (VRAM) |
|--------------|--------------------|------------------------|------------------------|
| Gráfico 1    | B8 0C 00 00        | 24 00 00 00            | 00 00 00 00            |
| Gráfico 2    | A8 12 00 00        | 5C 18 00 00            | E0 32 00 00            |
| Gráfico 3    | 40 10 00 00        | 44 3E 00 00            | 80 7D 00 00            |

¹ Ponteiros relativos, dentro do próprio contêiner.

Uma característica comum, é que cada DWORD tem `00 00` no final, dado que os contêineres são pequenos e dificilmente chegam nas casas hexadecimais dessa região. Foi utilizando essas informações que foi possível, pelo unpacker, extrair e remontar os contêineres. E essas mesmas informações podem possibilitar encontrar esses dados na rom a olho nu, através de editores hexadecimais.