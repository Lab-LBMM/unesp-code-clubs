## **Desafio:** Monitoramento de fauna por RFID
**Responsável:** Tobias

Um instituto de pesquisa monitora uma paisagem dividida em **cinco terrenos vizinhos**. Os animais capturados recebem uma **etiqueta RFID** com um código único (`tag`) e são soltos no mesmo local.

A paisagem é coberta por diversas antenas fixas, cuja localização (latitude e longitude) é conhecida. Cada antena pertence a um terreno, e são elas que delimitam onde cada terreno começa e termina. Cada antena tem **três receptores em alturas diferentes**. De tempos em tempos, cada receptor lê as etiquetas próximas e estima **a que distância** cada indivpiduo está.

Não há GPS nos animais: a posição de cada um precisa ser descoberta a partir das distâncias até os receptores que o leram.

O monitoramento é contínuo. **A cada 5 dias**, os pesquisadores vão a campo, coletam as leituras armazenadas nos últimos 5 dias e as levam para análise. Os dados disponíveis são de **3 coletas**. Além das leituras de campo, o instituto mantém uma planilha com a ficha de cada indivíduo marcado.

**Sua missão:** escrever um programa que analise esses dados e responda **o que está acontecendo na paisagem monitorada**.

> Todos os dados, inclusive as coordenadas, são **fictícios**.

---

### **Arquivos**

```
dados/
├── individuos.csv      # planilha do instituto (uma linha por indivíduo marcado)
├── antenas.csv         # localização e altura de cada receptor
├── terrenos.csv        # identificação de cada terreno
└── campo/              # uma planilha por coleta e terreno
    ├── 2026-10-06_T1.csv
    ├── 2026-10-06_T2.csv
    └── ...  (3 coletas × 5 terrenos = 15 arquivos)
```

| Arquivo | Colunas |
|---|---|
| `individuos.csv` | `tag`, `especie`, `nome_popular`, `familia`, `ordem`, `sexo`, `massa_g`, `terreno_marcacao`, `data_marcacao` |
| `antenas.csv` | `receptor`, `antena`, `terreno`, `lat`, `lon` (graus decimais), `altura_m` (metros, em relação ao solo) |
| `terrenos.csv` | `id`, `nome` |
| `campo/*.csv` | `data_hora`, `receptor`, `tag`, `distancia_m` (metros) |

Cada linha de `campo/*.csv` é **um receptor lendo uma etiqueta em um instante**. Cada arquivo traz as leituras feitas pelos receptores de um terreno nos 5 dias anteriores a uma coleta; o nome do arquivo indica a data da coleta e o terreno.

---

### **Objetivos**

Os níveis são indicados como 🟢 iniciante, 🟡 pré-intermediário, 🔴 intermediário, ⚫ avançado e 🟣 extra. Faça até onde conseguir!

#### Parte 1: Conhecendo os dados

1. 🟢 Qual período os dados cobrem? Quantos registros existem no total? E por terreno e por coleta? Quantas antenas e receptores há em cada terreno?
2. 🟢 Quantos indivíduos diferentes foram lidos em campo? Quantos estão cadastrados?
3. 🟢 Como as antenas e os terrenos estão distribuídos na paisagem? Represente graficamente.

#### Parte 2: Ecologia dos terrenos

4. 🟡 Para cada terreno, qual é a **riqueza** (número de espécies) e a **abundância** (número de indivíduos)?
5. 🟡 Qual a espécie mais abundante em cada terreno? E como os indivíduos se distribuem por gênero, família e ordem?
6. 🟡 Os terrenos são parecidos entre si quanto às espécies que abrigam?
7. 🟡 O que mudou ao longo dos dias? Algum indivíduo desapareceu, apareceu ou mudou de terreno?
8. 🟢 Represente graficamente como riqueza e abundância variam ao longo do tempo.
9. 🟣 Qual terreno é o mais diverso?

#### Parte 3: Onde estão os animais?

10. 🔴 Descubra a posição de cada animal ao longo do tempo, inclusive a **altura**.
11. 🟡 Represente graficamente a trajetória de um ou mais indivíduos na paisagem.
12. 🔴 Quanto cada indivíduo se desloca por dia? Com que velocidade?
13. 🟡 Em que altura cada espécie costuma estar?
14. 🟡 Em que horários cada espécie está ativa? Quais são diurnas, noturnas ou crepusculares?
15. 🔴 A qual terreno cada indivíduo pertence? Algum indivíduo usa mais de um terreno?
16. 🟣 Qual o tamanho da área usada por cada indivíduo?
17. 🟣 O que as posições dos animais revelam sobre a paisagem, além do que está nos arquivos?

#### Parte 4: Juntando tudo

18. 🔴 Crie uma forma de consultar um indivíduo pela `tag` e obter um resumo com tudo o que você descobriu sobre ele.

#### Desafio final: Mapa interativo da paisagem

19. ⚫ Construa uma **aplicação visual interativa** que reúna tudo o que você descobriu. Ela deve:
    - desenhar a paisagem com os **terrenos e seus contornos**, definidos pelas antenas, identificados pelo nome;
    - mostrar onde os animais estavam, permitindo **escolher quais observar** (por indivíduo, espécie, família, ordem ou terreno);
    - permitir **filtrar por altura**, por exemplo com um controle deslizante, para ver o que acontece no chão, nas árvores ou abaixo da superfície;
    - permitir **navegar no tempo**: escolher um dia, um horário ou um intervalo e acompanhar a movimentação dos animais;
    - ao selecionar um indivíduo, exibir o **resumo** da questão 21 e destacar a sua trajetória.

    Também vale incluir o que mais você achar útil: riqueza e abundância do que está sendo exibido, horários de atividade, áreas mais usadas, indivíduos que mudaram de terreno, o que as posições revelam sobre a paisagem...
