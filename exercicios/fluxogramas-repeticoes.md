# Lista de Exercícios: Algoritmos e Estruturas de Repetição
**Instruções:** Todas as questões a seguir devem ser resolvidas **exclusivamente através de fluxogramas** utilizando a notação padrão (Início/Fim, Entrada/Saída, Processamento e Decisão). Não é permitido o uso de pseudocódigo ou linguagens de programação.

---

## Parte 1: Enunciados Diretos e Objetivos

### 1. Contagem Regressiva
* **Enunciado:** Construa um fluxograma que exiba uma contagem regressiva de 10 até 1 na tela.
> **Dica:** Utilize uma variável contadora inicializada em 10 e, a cada repetição, subtraia 1 dela até que ela seja menor que 1.

### 2. Tabuada do 5
* **Enunciado:** Desenhe um fluxograma que calcule e mostre os resultados da tabuada do número 5 (de $5 \times 1$ até $5 \times 10$).
> **Dica:** Você precisará de uma estrutura que repita 10 vezes, multiplicando o 5 pelo valor atual do contador (1 a 10).

### 3. Somatório de Números
* **Enunciado:** Crie um fluxograma que leia 5 números inteiros fornecidos pelo usuário e, ao final, mostre a soma total deles.
> **Dica:** Use uma variável acumuladora (ex: `soma = 0`) e vá somando o número digitado a ela dentro do laço de repetição.

### 4. Números Pares até 20
* **Enunciado:** Elabore um fluxograma que exiba todos os números pares no intervalo de 1 a 20.
> **Dica:** O contador pode começar em 2 e ser incrementado de 2 em 2 a cada iteração, ou você pode testar se `contador MOD 2 == 0`.

### 5. Média de Notas
* **Enunciado:** Desenhe um fluxograma que receba as notas de 4 avaliações de um aluno, calcule e exiba a média aritmética simples.
> **Dica:** Repita a leitura das notas 4 vezes, acumule o valor total e, *apenas fora do laço*, divida o total por 4.

### 6. Fatorial de um Número
* **Enunciado:** Construa um fluxograma que leia um número inteiro positivo $N$ e calcule o seu fatorial ($N!$).
> **Dica:** Lembre-se que $5! = 5 \times 4 \times 3 \times 2 \times 1$. Inicialize uma variável de resultado em 1 e multiplique-a pelo contador que vai decrescendo até 1.

### 7. Validação de Entrada
* **Enunciado:** Crie um fluxograma que peça para o usuário digitar uma nota entre 0 e 10. Se a nota for inválida (menor que 0 ou maior que 10), o programa deve continuar pedindo a nota até que uma entrada válida seja fornecida.
> **Dica:** A condição de parada do laço deve ser o fato de a nota estar no intervalo correto. Enquanto não estiver, o fluxo retorna para a etapa de leitura.

### 8. Quadrado dos Números
* **Enunciado:** Desenhe um fluxograma que exiba o quadrado de cada número inteiro de 1 a 10.
> **Dica:** A cada passo do laço, pegue o valor atual do contador e exiba o resultado de `contador * contador`.

### 9. Multiplicação por Somas Sucessivas
* **Enunciado:** Elabore um fluxograma que leia dois números inteiros ($A$ e $B$) e calcule o produto de $A \times B$ utilizando apenas a operação de adição.
> **Dica:** Some o valor de $A$ a si mesmo $B$ vezes (ou vice-versa) utilizando uma estrutura de repetição e uma variável acumuladora.

### 10. Descobrir o Maior Número
* **Enunciado:** Crie um fluxograma que leia 10 números inteiros e, ao final, exiba qual foi o maior número digitado.
> **Dica:** Inicialize uma variável `maior` com o primeiro número lido. A cada nova repetição, compare o número atual com `maior`; se o atual for maior, atualize a variável.

---

## Parte 2: Enunciados Contextualizados

### 11. O Controle de Carga do Elevador
* **Enunciado:** Um elevador de carga tem a capacidade máxima estrita de 500 kg. Crie um fluxograma para o sistema desse elevador. O algoritmo deve ler sucessivamente o peso de cada caixa que é colocada nele. À medida que cada caixa é adicionada, o sistema deve atualizar o peso total acumulado. O processo de leitura deve parar imediatamente quando o peso total atingir ou ultrapassar os 500 kg, ou se o operador digitar o peso `0` (indicando que não há mais caixas). Ao final, o fluxograma deve exibir o peso total final e se a capacidade máxima foi estourada.

### 12. Monitoramento de Sensor de Temperatura
* **Enunciado:** Em uma usina química, um sensor monitora a temperatura de um reator minuto a minuto. O sistema deve coletar 60 leituras de temperatura (equivalente a uma hora). No entanto, por motivos de segurança, se qualquer leitura individual registrar uma temperatura estritamente maior que 150°C, o algoritmo deve interromper a coleta imediatamente e acionar uma mensagem de "ALERTA CRÍTICO". Caso consiga terminar as 60 leituras sem nenhum incidente, deve exibir a "Temperatura Média" do período. Projete o fluxograma.

### 13. O Desafio do Inventário do Arqueólogo
* **Enunciado:** Um arqueólogo encontrou um baú com diversas moedas antigas de pesos variados. Ele quer catalogar as moedas, mas decidiu que só vai parar quando encontrar uma moeda que pese exatamente 0 gramas (um erro de digitação proposital que ele usa como flag de parada). Durante o processo, ele precisa saber quantas moedas tinham peso superior a 50 gramas (consideradas moedas pesadas de ouro) e quantas tinham peso igual ou inferior a 50 gramas. Modele o fluxograma que faça essa contagem e exiba os dois totais no fim.

### 14. Sistema de Caixa de Supermercado
* **Enunciado:** Você está desenvolvendo o módulo de fechamento de compras de um caixa de supermercado. O algoritmo deve ler o preço de cada produto passado pelo leitor. Como o número de produtos varia para cada cliente, a leitura deve ser encerrada quando for digitado o valor `0`. Após encerrar a leitura dos itens, o sistema deve aplicar um desconto de 10% caso o valor total da compra seja superior a R$ 200,00. O fluxograma deve exibir o valor final que o cliente deve pagar.

### 15. Economia Diária (O Cofre de Moedas)
* **Enunciado:** Uma criança decidiu poupar dinheiro para comprar um brinquedo que custa R$ 100,00. Ela começará com o cofre vazio e, todos os dias, colocará uma quantidade de moedas (o valor poupado no dia será informado no algoritmo). Construa um fluxograma que repita a entrada do valor diário poupado e verifique o saldo acumulado. O algoritmo deve parar assim que o saldo atingir ou ultrapassar o valor do brinquedo, exibindo quantos dias foram necessários para alcançar o objetivo.

### 16. Análise de Desempenho de uma Maratona
* **Enunciado:** Um treinador de atletismo registrou o tempo (em minutos) que seu atleta levou para completar cada uma das 10 voltas de um circuito de treino. O treinador precisa de um sistema que analise esses dados e informe ao final: qual foi o tempo da volta mais rápida (menor tempo) e a média de tempo das voltas. Elabore o fluxograma para resolver este problema.

### 17. Controle de Qualidade na Linha de Produção
* **Enunciado:** Uma fábrica de peças automotivas testa lotes de peças eletrônicas. Cada lote possui exatamente 50 peças. Um robô testa peça por peça e atribui o código `1` para "Peça Aprovada" e código `2` para "Peça Reprovada". Elabore um fluxograma que processe as respostas do robô para um lote completo e, ao final, exiba o total de peças aprovadas, o total de peças reprovadas e o percentual de aprovação daquele lote.

### 18. Pesquisa Habitacional da Prefeitura
* **Enunciado:** A prefeitura de uma cidade está realizando uma pesquisa estatística com seus cidadãos para planejamento urbano. O entrevistador coleta duas informações por habitante: o salário e o número de filhos. A pesquisa é encerrada assim que for digitado um salário negativo. O algoritmo representado no fluxograma deve calcular e exibir: a média salarial da população entrevistada e a maior quantidade de filhos encontrada entre as famílias.

### 19. O Jogo de Adivinhação Limitado
* **Enunciado:** Em um jogo digital, o computador escolheu um número secreto igual a 42. O jogador tem, no máximo, 5 tentativas para adivinhar o número. A cada tentativa, o algoritmo lê o palpite do jogador. Se o jogador acertar, o jogo deve parar imediatamente e exibir "Você Ganhou!". Se o palpite estiver errado, o jogo deve dizer se o palpite foi maior ou menor que o número secreto e permitir a próxima tentativa. Se as 5 tentativas acabarem sem acerto, o fluxograma deve exibir "Game Over". Desenhe a lógica em fluxograma.

### 20. Gerenciamento de Consumo de Dados de Internet
* **Enunciado:** Um usuário possui um plano de dados móveis mensal de 20 GB (20.000 MB). Ele quer monitorar seu consumo diário. O fluxograma deve ler, dia após dia, a quantidade de MB consumida pelo usuário. À medida que os dias passam, o sistema subtrai o consumo da franquia restante. O algoritmo deve rodar por no máximo 30 dias (um mês), mas se a franquia acabar antes (franquia menor ou igual a zero), o sistema deve interromper a repetição e avisar: "Franquia esgotada no dia X". Se chegar ao 30º dia com saldo, deve exibir o saldo restante. Modele o fluxograma.
