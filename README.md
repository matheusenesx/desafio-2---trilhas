# Desafio 02 — Investigando o desempenho de alunos de um cursinho

**Integrantes:**
- MATHEUS FELIPE CAVALCANTE ENES
- GUSTAVO COELHO LIMA

**Notebook completo (executado e comentado):** [`analise_cursinho.ipynb`](analise_cursinho.ipynb)
**Base original (sem alterações):** [`dados/cursinho_notas.csv`](dados/cursinho_notas.csv)

---

## 1. A base escolhida

Usamos a base fictícia **`cursinho_notas.csv`**, com o desempenho de alunos de um cursinho preparatório no simulado final. São 368 linhas (360 alunos depois de remover repetições) e 8 colunas: turno, bairro, idade, horas de estudo por semana, faltas, se o aluno fez simulados de treino e a nota final (0 a 100).

Escolhemos essa base porque:
- tem mais de 300 linhas, como o desafio pede;
- mistura variáveis numéricas (horas de estudo, faltas, nota) e categóricas (turno, fez simulados), o que permite comparar grupos com teste de hipótese e também medir relações entre números;
- tem um contexto de negócio claro: a coordenação de um cursinho precisa decidir onde investir esforço para melhorar os resultados dos alunos;
- tem problemas de qualidade de propósito, o que nos deu a chance de praticar a limpeza de dados.

## 2. As perguntas

| # | Pergunta | Tipo de análise |
|---|---|---|
| 1 | Quem fez os simulados de treino tira nota maior? | Comparação de dois grupos + **teste de hipótese** |
| 2 | Mais horas de estudo por semana acompanham notas maiores? | Correlação e regressão |
| 3 | Manhã e noite têm notas diferentes? Mais faltas acompanham notas menores? | Comparação de grupos + correlação |

**Por que importam para o negócio:** quem coordena o cursinho decide onde gastar tempo e dinheiro.
- Se os simulados se associam a notas maiores, vale incentivar e ampliar essa prática (pergunta 1).
- Se o estudo fora da aula está ligado ao desempenho, vale orientar e cobrar uma rotina de estudo (pergunta 2).
- Se os turnos têm desempenhos diferentes, pode ser preciso reorganizar professores ou aulas; se não têm, não há motivo para mexer nisso. E se faltar prejudica a nota, vale acompanhar alunos com muitas faltas (pergunta 3).

## 3. Preparação dos dados

Todo o tratamento foi feito numa **cópia** da base; o arquivo original ficou intacto.

| Problema encontrado | O que fizemos |
|---|---|
| 8 linhas totalmente repetidas | Removidas com `drop_duplicates()` |
| `turno` escrito de várias formas (`Manhã`, `manha`, `NOITE`...) | Padronizado para `Manhã` e `Noite` |
| `fez_simulados` com abreviações (`S`, `N`) | Padronizado para `Sim` e `Não` |
| 22 valores ausentes em `horas_estudo_semana` e 6 em `nota_final` | **Não preenchemos**; cada análise usa só as linhas completas para as colunas necessárias |
| Idades impossíveis (200 e 180) | Viraram ausentes. Poderiam ser digitação de 20 e 18, mas preferimos não adivinhar |

```python
df = df_raw.drop_duplicates().copy()
df['turno'] = df['turno'].str.strip().str.lower().map({'manha': 'Manhã', 'manhã': 'Manhã', 'noite': 'Noite'})
df['fez_simulados'] = df['fez_simulados'].str.strip().str.upper().str[0].map({'S': 'Sim', 'N': 'Não'})
df.loc[~df['idade'].between(10, 80), 'idade'] = np.nan
```

## 4. Análise

Usamos `pandas` para organizar os dados, `scipy.stats` para os testes e `matplotlib`/`seaborn` para os gráficos. O código completo e as saídas estão no notebook. Resumo de como respondemos cada pergunta:

**Pergunta 1** — separamos os alunos em dois grupos (fez / não fez simulados), calculamos média, mediana e desvio padrão da nota e aplicamos um teste de hipótese:
```python
sim = q1.loc[q1['fez_simulados'] == 'Sim', 'nota_final']
nao = q1.loc[q1['fez_simulados'] == 'Não', 'nota_final']
t, p = stats.ttest_ind(sim, nao, equal_var=False)       # teste t de Welch
u, p_u = stats.mannwhitneyu(sim, nao, alternative='two-sided')
```

**Pergunta 2** — correlação de Pearson e Spearman entre horas de estudo e nota, mais uma regressão linear simples:
```python
r, p_r = stats.pearsonr(q2['horas_estudo_semana'], q2['nota_final'])
reg = stats.linregress(q2['horas_estudo_semana'], q2['nota_final'])
```

**Pergunta 3** — mesmo tipo de teste da pergunta 1 para manhã × noite, e correlação de Spearman entre faltas e nota.

## 5. Estatística e visualizações

- **Nota final:** média de 56,6, mediana de 56,2, entre 27,9 e 87,5. A distribuição é aproximadamente simétrica, sem valores absurdos, o que permite usar testes baseados na média.
- **Simulados:** média de **59,4** para quem fez e **53,9** para quem não fez (diferença de 5,5 pontos). O boxplot mostra o grupo "Sim" deslocado para cima.
- **Horas de estudo:** o gráfico de dispersão com a reta mostra uma subida clara. Correlação de Pearson r ≈ **0,51**; regressão: nota ≈ 40,4 + 1,76 × horas (R² ≈ 0,26). Cada hora extra por semana acompanha cerca de 1,8 ponto a mais, e as horas explicam cerca de um quarto da variação das notas.
- **Simulados × horas de estudo:** os dois grupos estudam o mesmo tanto em média (≈ 9,2 h/semana). Por faixa de estudo, a vantagem de quem faz simulados é de ≈ 0,7 ponto até 6 h, ≈ 4,6 pontos entre 6 e 10 h e ≈ 8,0 pontos acima de 10 h.
- **Turnos:** Manhã 56,9 × Noite 56,4, praticamente iguais; os boxplots se sobrepõem.
- **Faltas:** correlação de Spearman ≈ −0,16: quem falta mais tende a tirar nota um pouco menor, mas a relação é fraca.

## 6. Teste de hipótese

- **H0:** a nota média de quem fez simulados é igual à de quem não fez.
- **H1:** as notas médias são diferentes (teste bilateral).
- **Nível de significância:** α = 0,05.
- **Teste:** t de Welch (não assume variâncias iguais), conferido com Mann-Whitney (não assume normalidade).
- **Resultado:** t = 4,66, **p ≈ 0,000005** (Mann-Whitney: p ≈ 0,00001). Diferença de 5,5 pontos, IC 95% aproximado de 3,2 a 7,8, d de Cohen ≈ 0,50 (efeito médio).

**O que o valor-p significa:** se, na verdade, simulados não tivessem relação nenhuma com a nota, a chance de encontrar uma diferença tão grande quanto a observada seria de cerca de 0,0005%. Como isso é muito menor que 5%, **rejeitamos H0**: a diferença é estatisticamente significativa. O valor-p não diz que o simulado *causa* a nota maior, só que a diferença dificilmente é obra do acaso.

No mesmo formato, o teste de turnos (manhã × noite) deu p ≈ 0,67: **não rejeitamos H0**, ou seja, os dados não mostram diferença entre os turnos.

## 7. Conclusões

- **Simulados:** quem fez simulados tirou notas significativamente maiores. A vantagem aparece principalmente entre quem estuda mais de 6 h por semana.
- **Estudo fora da aula:** é o fator mais ligado à nota nesta base (r ≈ 0,51), mas explica só cerca de um quarto da variação.
- **Turnos:** sem diferença de desempenho.
- **Faltas:** relação fraca com notas menores.

**O que isso muda para quem decide:**
- vale incentivar simulados, acompanhando os resultados antes de concluir que eles são a causa da melhora;
- vale estimular uma rotina de estudo semanal;
- pelos dados, não há motivo para reorganizar os turnos por causa de desempenho;
- acompanhar alunos com muitas faltas pode ajudar, mas não deve ser a prioridade principal.

**Limitações:** a base é fictícia e observacional (associação não é causa); não sabemos o perfil prévio dos alunos nem a dificuldade do simulado final; valores ausentes foram excluídos das análises em que faltavam, não preenchidos.

## 8. Reflexão

**O que ficou mais fácil em Python do que em uma planilha:**
- limpar de uma vez só categorias escritas de formas diferentes e linhas repetidas, com poucas linhas de código que ficam registradas e podem ser rodadas de novo;
- fazer o teste de hipótese, a correlação e a regressão sem montar fórmulas célula por célula;
- refazer a análise inteira ("Reiniciar e executar tudo") se a base mudar, em vez de repetir passos manuais;
- gerar vários gráficos padronizados e deixar o raciocínio, o código e os resultados juntos no mesmo documento.

**Como a equipe dividiu o trabalho:**
_O Matheus ficou responsável pela preparação dos dados: ele identificou as linhas repetidas, as categorias escritas de formas diferentes, os valores ausentes e as idades impossíveis, e fez a limpeza. O Gustavo ficou responsável pelas análises e pelo teste de hipótese: ele calculou as estatísticas, montou os gráficos e interpretou o valor-p. Os dois escolheram a base e as perguntas juntos, revisaram o notebook um do outro e escreveram o README e as conclusões em conjunto._

---

## Como reproduzir
```bash
pip install -r requirements.txt
jupyter notebook analise_cursinho.ipynb   # Kernel > Reiniciar e executar tudo
```
O notebook lê a base com caminho relativo: `pd.read_csv('dados/cursinho_notas.csv')`.
