# Experimento 2: Pipes and Filters (triagem de currículos)

## Questões exploratórias

1. **Qual parte recebe dados brutos e qual parte apresenta o resultado final?**
   O producer `LeitorDeCurriculos` (filtros/producer.py:8) converte os dicionários de `CURRICULOS_BRUTOS` em `Curriculo`. O consumer `RelatorioDeTriagem` (filtros/consumer.py:7) ordena os aprovados por score decrescente e imprime o relatório.

2. **Em que etapas itens deixam de seguir pelo pipe? Em que etapa eles são transformados sem descarte?**
   Os testers descartam: `ValidadorDeCurriculo` (nome ausente, e-mail sem `@`, experiência negativa) e os dois filtros de critérios (`FiltroPorExperienciaMinima`, `FiltroPorPretensaoSalarial`). `NormalizadorDeCampos` (nome title-case, habilidades lowercase) e `CalculadorDeScore` (converte `Curriculo` em `ResultadoTriagem` com score) transformam sem descartar: todo registro que chega sai transformado.

3. **Por que o ranking pertence ao fim do fluxo? Que efeito teria reorganizar filtros?**
   O ranking precisa do conjunto final, depois dos testers; ordenar cedo reordenaria dados que ainda serão descartados. Os dois testers de critério são independentes entre si, então trocá-los de ordem mantém o mesmo conjunto. Mover `CalculadorDeScore` para antes de `FiltroPorExperienciaMinima` quebraria o filtro: ele espera `Curriculo`, e o transformer entrega `ResultadoTriagem`. No experimento, o mínimo de 4 anos descartou Elena no `FiltroPorExperienciaMinima` antes do score, e o ranking mostrou apenas Ana e Diego.

## Condição alterada

Em `main.py`, o critério da vaga mudou: `experiencia_minima` de `3` para `4` anos. A hipótese: um tester no meio do pipe descartaria um candidato que antes seguia, alterando a contagem de aprovados e o ranking.

## O que a saída revelou

Comparando `saida-antes.txt` e `saida-depois.txt`:

- Antes: `[REPROVADO] Elena Souza: 3 ano(s) < mínimo 3` não aparecia; 3 aprovados (Ana 100%, Elena 100%, Diego 75%).
- Depois: surge `[REPROVADO] Elena Souza: 3 ano(s) < mínimo 4`; aprovados caem para 2 (Ana 100%, Diego 75%).

Elena parou no `FiltroPorExperienciaMinima` (testers.py:29-48), antes do `CalculadorDeScore`. O ranking final mudou porque o score existe apenas para quem atravessa todos os testers.

## Responsabilidade arquitetural relacionada

A mudança ficou contida no papel de Tester. `FiltroPorExperienciaMinima` avalia o critério de experiência e descarta Elena; o producer, o normalizador, o tester de pretensão salarial, `CalculadorDeScore` e o consumer mantêm o mesmo código. Cada filtro carrega uma responsabilidade única e um contrato de entrada, saída e rejeição que não depende dos vizinhos. O ranking final muda porque o pipe é sequencial: quem para num tester nunca chega ao `CalculadorDeScore`, e o `Consumer` só recebe quem passou por todos os critérios.
