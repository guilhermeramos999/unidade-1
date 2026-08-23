# Experimento 3: Microkernel (faturamento por plugins)

## Questões exploratórias

1. **Que contrato o núcleo conhece e quais detalhes ele deixa para os plugins?**
   O núcleo conhece `PluginFaturamento` (nucleo.py:13-23): propriedade `nome` e método `processar(fatura, resultado)`. Os plugins guardam os detalhes: alíquotas por categoria (ICMS-SP), tabela de frete por estado (frete.py), regras de e-mail (notificacao.py). O `PluginRegistry` agrupa por categoria, e o núcleo nunca referencia uma implementação concreta.

2. **Como a ordem por categoria afeta o total e a notificação?**
   `ORDEM_CATEGORIAS = ["impostos", "frete", "notificacao"]` (nucleo.py:58) põe os impostos no `ResultadoEmissao` antes do frete; a notificação roda por último e lê o `valor_total` fechado. Por isso a mensagem do e-mail mudou junto com o frete. Reordenar categorias trocaria o que a notificação enxerga e o total final.

3. **Quais regras contribuem para uma fatura de SP, uma de RJ e uma de valor alto? Onde a saída mostra isso?**
   A saída lista `resultado.impostos`, frete e total por fatura. #1001 (SP, eletrônico+serviço): `ICMS-SP` R$1.300 + `ISS-SP` R$100 + frete R$15. #1002 (RJ, eletrônico+mobiliário): `ICMS-RJ` R$1.680 + frete R$22 (impostos SP não aplicam; ISS só cobre serviço). #1003 (SP, valor alto): `ICMS-SP` R$9.000 + frete R$15. `imprimir_resultado` (main.py:30-35) imprime o dicionário `impostos`; cada plugin contribui só quando seu contexto (estado/categoria) se aplica. A fatura #1004 (MG) mostra o `ICMS-MG` registrado dinamicamente sem alterar o núcleo.

## Condição alterada

Em `plugins/frete.py`, `FreteCorrespondenciaPlugin` mudou `ISENCAO_ACIMA_DE` de `R$5.000,00` para `R$100.000,00`. A hipótese: o plugin de frete passaria a contribuir com o total de todas as faturas (todas entre R$8.400 e R$75.000), sem acionar a isenção.

## O que a saída revelou

Comparando `saida-antes.txt` e `saida-depois.txt`:

- Antes: todas as faturas com `Frete: R$0.00` (todas acima de R$5k). Totais: #1001 R$13.400, #1002 R$10.080, #1003 R$84.000, #1004 R$53.100.
- Depois: frete cobrado por estado: #1001 SP `R$15.00` (total R$13.415), #1002 RJ `R$22.00` (R$10.102), #1003 SP `R$15.00` (R$84.015), #1004 MG `R$25.00` (R$53.125).

A mudança em um plugin alterou todos os totais e as mensagens de notificação, que exibem o total. Só o `FreteCorrespondenciaPlugin` mudou. A tabela `TABELA = {SP: 15, RJ: 22, MG: 25, ...}` em `frete.py`, antes inerte porque todas as faturas passavam da isenção, definiu o frete das quatro faturas.

## Responsabilidade arquitetural relacionada

A alteração ficou contida no plugin `FreteCorrespondenciaPlugin`. Nenhuma linha do núcleo (`nucleo.py`, `ORDEM_CATEGORIAS`, `PluginRegistry`) mudou, e o frete passou a ser cobrado nas quatro faturas. O núcleo orquestra a execução por categoria e mantém o contrato estável (`PluginFaturamento.processar`); a regra variável, o limiar de isenção, pertence ao plugin. A mensagem de e-mail mudou junto com o total porque o plugin de notificação lê `resultado.valor_total` já fechado pelo núcleo. Uma mudança de dado se propaga sem exigir mudança de código em outro plugin. As extensões continuam isoladas.
