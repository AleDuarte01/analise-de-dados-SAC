# Análise de Dados - Atendimento ao Cliente (SAC)

Projeto desenvolvido em equipe durante o bootcamp de Análise de Dados da Generation Brasil.

## Sobre o Projeto
O objetivo desta análise foi investigar os dados de atendimento ao cliente (SAC) para entender por que algumas notas de satisfação eram baixas e o que fazia alguns atendimentos demorarem tanto. Para isso, cruzamos duas tabelas: a de chamados realizados e a de cadastro dos clientes.

## O que foi feito passo a passo
1. Conferência dos dados: Verificamos se havia informações faltando (nulos), erros de digitação ou IDs de clientes duplicados.
2. Cálculos estatísticos: Calculamos a média, mediana, moda e desvio padrão do tempo de atendimento e da nota de satisfação para entender o comportamento geral da operação.
3. Cruzamento de tabelas: Juntamos a tabela de chamados com a de clientes (usando o merge do Pandas) para comparar o atendimento por tipo de cliente, motivo do contato e canal utilizado.
4. Gráficos e conclusões: Criamos gráficos (boxplot e gráfico de barras) para visualizar os problemas e propor melhorias práticas.

## Principais Descobertas
* Resolver no primeiro contato faz toda a diferença: Quando o problema do cliente é resolvido logo na primeira ligação ou mensagem, a nota média sobe de 2,60 para 4,24 e o tempo médio cai de 23,40 minutos para 8,71 minutos.
* Clientes atendidos fora do canal preferido: Mais de 71% dos clientes não foram atendidos pelo canal que eles tinham cadastrado como favorito (como chat, telefone ou e-mail).
* Atendimentos muito longos puxam a média para cima: A maioria dos chamados é rápida (metade dura até 13 minutos, e o tempo mais comum é 8 minutos), mas alguns casos demoram até 101 minutos, o que faz a média geral subir para 15,60 minutos.

## Ferramentas Utilizadas
* Python
* Pandas (para organizar, calcular e cruzar as tabelas)
* Matplotlib e Seaborn (para criar os gráficos)
* Google Colab
