# Respostas do Trabalho - Pipeline de ML

## Identificação do Grupo

- **Integrantes:**
  1. Nome: Anderson Viana de Carvalho Júnior
  2. Nome:
  3. Nome:
  4. Nome:

---

## Parte 1: Resultados do Pipeline

### 1.1 O pipeline executou sem erros?
<!-- Marque com X a opção correta -->
- [X] Sim
- [ ] Não

### 1.2 F1-Score obtido:
<!-- Copie o valor exibido ao final da execução -->
```
F1-Score: 0.4043
```

### 1.3 Cole aqui o output final do pipeline:
<!-- Execute: python main.py e copie a saída -->
```
(cole o output aqui)

🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀
INICIANDO PIPELINE DE ML
🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀


[ETAPA 1/4] Carregando dados...
==================================================
EXPLORAÇÃO DOS DADOS
==================================================
Shape do DataFrame (linhas, colunas):
Shape: (5000, 8)

Tipos de cada coluna:
cliente_id              int64
idade                   int64
renda_mensal          float64
tempo_conta_meses       int64
num_produtos            int64
tem_cartao_credito      int64
score_credito         float64
respondeu_campanha      int64
dtype: object

Primeiras 5 linhas:
   cliente_id  idade  renda_mensal  tempo_conta_meses  num_produtos  tem_cartao_credito  score_credito  respondeu_campanha
0           1     56      46917.46                229             4                   1          600.0                   1
1           2     69      41274.41                  9             3                   0          758.2                   0
2           3     46      40649.98                 25             2                   1          595.7                   1
3           4     32      44336.79                217             5                   1          584.3                   0
4           5     60      35301.68                225             4                   0          797.8                   0

==================================================

DISTRIBUIÇÃO DO TARGET
------------------------------
Contagem de cada valor do target
respondeu_campanha
0    2803
1    2197
Name: count, dtype: int64

Proporção (percentual) de cada valor
respondeu_campanha
0    0.5606
1    0.4394
Name: proportion, dtype: float64
------------------------------

[ETAPA 2/4] Validando dados...
C:\Users\Anderson de Carvalho\Desktop\AULA\Módulo 2\Atividade\venv\Lib\site-packages\pandera\_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:


#old import
import pandera as pa

#new import
import pandera.pandas as pa


If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:


export DISABLE_PANDERA_IMPORT_WARNING=True


  warnings.warn(_future_warning, FutureWarning)
Validando dados...
✅ Dados válidos!

[ETAPA 3/4] Treinando modelo...
Dados de treino: 4000 registros
Dados de teste: 1000 registros
Treinando modelo...
✅ Modelo treinado!
Modelo salvo em: models/modelo_campanha.pkl

[ETAPA 4/4] Avaliando modelo...

==================================================
RESULTADOS DA AVALIAÇÃO
==================================================

📊 MÉTRICAS:
   Accuracy:  0.5550 (55.50%)
   Precision: 0.4951
   Recall:    0.3416
   F1-Score:  0.4043

📋 MATRIZ DE CONFUSÃO:
   Verdadeiros Negativos (TN): 404
   Falsos Positivos (FP):      154
   Falsos Negativos (FN):      291
   Verdadeiros Positivos (TP): 151

==================================================
🎯 F1-SCORE FINAL: 0.4043
==================================================

✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅
PIPELINE CONCLUÍDO COM SUCESSO!
✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅✅

📝 Anote o F1-Score no arquivo RESPOSTAS.md: 0.4043

```

---

## Parte 2: Interpretação dos Resultados

### 2.1 O modelo é bom ou ruim? Por quê? 
<!-- Considere: F1 de 0.5 seria jogar moeda. Acima de 0.5 = melhor que aleatório. -->

Ruim, uma vez que o valor do F1-Score foi inferior a 0.5


### 2.2 O dataset é balanceado ou desbalanceado? Como você descobriu?
<!-- Dica: veja a proporção da variável target na exploração dos dados -->

É um pouco desbalanceado, considerando que o percentual do valor 0 é de aproximadamente 56%.

### 2.3 Por que usamos F1-Score e não apenas Accuracy neste caso?
<!-- Dica: pense no que aconteceria se o modelo previsse sempre 0 -->

Porque o F1-Score traz uma média harmônica de Precisão e Recall, configurando-se como uma melhor métrica para classes desbalanceadas. Enquanto que a Accuracy, que foca no percentual de acertos totais, poderia trazer um resultado fruto de "chutes" e assim falhar em detectar o que deveria.

---

## Parte 3: Validação de Dados

### 3.1 Liste as validações Pandera que você implementou:
<!-- Descreva cada validação que você adicionou -->

1. cliente_id:  Tipo: int; Não pode ser nulo; Deve ser único = int, nullable=False, unique=True
2. idade: Tipo: int; Valores entre 18 e 80 = int, Check.in_range(18, 80)
3. renda_mensal: Tipo: float; Valores entre 1000 e 50000 = float, Check.in_range(1000, 50000)
4. score_credito: Tipo: float; Valores entre 300 e 850 = float, Check.in_range(300, 850)
5. respondeu_campanha: Tipo: int; Valores permitidos: 0 ou 1 = int, Check.isin([0, 1]) 
              

### 3.2 Por que validar dados ANTES de treinar o modelo?
<!-- Pense no contexto de produção: o que aconteceria se dados inválidos entrassem no modelo? -->

Validar dados antes de treinar o modelo é importante, pois pode haver dados inconsistentes e inválidos que comprometeriam o resultado apresentado pelo modelo. 



---

## Parte 4: Versionamento

### 4.1 Liste os commits que vocês fizeram (copie do git log):
<!-- Execute: git log --oneline e cole aqui -->
```
(cole o output do git log aqui)

8c4dc11 (HEAD -> master, origin/master) acrescenta  arquivo ../models/
f735f58 arquivo validar.py alterado com respostas dos TODOs
9a3006d corrige arquivo treinar.py. Codigo corrigido e funcionando
1312fa9 arquivo treinar.py alterado com respostas dos TODOs
ff8d3d4 finaliza TODOs de carregar.py
fbf11eb realiza TODO 6 - Mostre a proporção (percentual) de cada valor
cda5a40 realiza TODO 5 -Mostra a contagem de cada valor do target
07a76e7 realiza TODO 4 - Mostra as 5 primeiras linhas
046a911 realiza TODO 3 - Mostra os tipos de cada coluna
0aec61b realiza TODO 2 - Mostre o shape do DataFrame (linhas, colunas)
dba9076 realiza TODO 1

```

### 4.2 Por que mensagens de commit descritivas são importantes?
<!-- Pense: se outra pessoa olhar o histórico, vai entender o que foi feito? --> 

As mensagens de commit são importantes enquanto referência e lastro de alterações feitas no código, ajudando o desenvolvimento do trabalho e sua melhora. O histórico descritivo ajuda a escolher o melhor momento a retomar o código, caso seja necessário. 



---

## Parte 5: Reflexão (Opcional)

### 5.1 Qual foi a maior dificuldade do grupo?

Por ser um conteúdo novo para mim, o início da atividade foi mais complicado no sentido de sentir segurança naquilo que estava fazendo e de encontrar referências nas aulas passadas. Ao longo da atividade, fui compreendendo melhor o que deveria ser feito e como fazê-lo.  

### 5.2 O que vocês fariam diferente se fossem refazer?

Talvez ser mais célere na resolução dos códigos e deixar que a execução dele mostrasse se estava estava correto ou não.

---

**Data de entrega:** 15/12/2025
