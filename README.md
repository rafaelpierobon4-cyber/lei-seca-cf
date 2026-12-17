# Lei seca da CF

Texto da Constituição Federal de 1988 (arts. 1º a 250, sem o ADCT e sem os dispositivos revogados), dividido em partes curtas para o widget "Lei seca da CF" no Claude.

- Fonte do texto: edição do Senado Federal, compilada até a Emenda Constitucional nº 139/2026 (licença CC0).
- `cf/NNN.json`: blocos de 100 partes, em ordem. Cada item é `[referência, parte, total de partes, texto, vezes cobrado, bancas, pergunta, contexto, seção, como caiu, pegadinha, questões erradas, questões]`: o contexto é o começo do caput, parágrafo ou inciso de onde o dispositivo sai; a seção é o nome do capítulo ou da seção da CF.
- As contagens de cobrança vêm do banco de questões do site Meu Vade Mecum (17/12/2026).
- `inicios.json`: a posição da primeira parte de cada dispositivo, para o sorteio diário.
- `raiox.json`: os dispositivos com questões no seu banco, como `[posição, peso]`; o peso cresce com as questões erradas.
