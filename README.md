![Um viaduto desenhado a nanquim se transforma nas barras de um cronograma.](assets/viaduto.jpg)

# Dá pra dar `git diff` numa obra?

Sou o Vagner, vibe coder e responsável por automação e IA na área técnica da Profitto Gestão de Contratos. Gosto de programar a partir de perguntas que aparecem na obra. Uma das minhas favoritas surge quando chegam duas versões do mesmo cronograma.

```diff
- Concretagem do tabuleiro · 12/08
+ Concretagem do tabuleiro · 19/08  (+7 dias)
```

**A concretagem ficou prevista pra uma semana depois. A entrega do viaduto também atrasou sete dias?**

<details>
<summary>Como eu investigaria esses sete dias</summary>

Primeiro, sigo a sequência de atividades que depende dessa concretagem. Se havia folga suficiente, a entrega pode continuar no mesmo dia. Se a mudança atingiu o caminho crítico, confiro quanto o marco de entrega se deslocou entre as duas versões. Depois abro o diário de obra para entender o que aconteceu no campo naquela semana.

</details>

Essa curiosidade também vira ferramenta em outras partes da obra.

- **Diários de obra.** Cruzo os registros de vários dias para responder perguntas como “quando essa frente parou e em qual diário aparece a retomada?”
- **Reuniões.** Faço a transcrição virar uma pauta de acompanhamento. Na reunião seguinte, dá pra puxar o que ficou combinado, quem assumiu cada ação e o que ainda está em aberto.
