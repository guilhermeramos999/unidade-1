# Experimento 1: Camadas (agenda clínica)

## Questões exploratórias

1. **Onde a entrada é convertida em uma chamada ao serviço e onde a resposta HTTP é formatada?**
   `AgendaController.post_consulta` (apresentacao.py:40-60) converte o corpo do request em `SolicitacaoAgendamento` e o repassa a `AgendamentoServico.agendar`. O controller serializa o retorno em `Resposta(status, corpo)`.

2. **Qual regra impede o conflito de agenda? Que objeto do domínio ajuda a expressá-la?**
   A varredura em `AgendamentoServico.agendar` (servicos.py:74-84) compara o novo intervalo com todas as consultas do médico na data (`listar_por_medico`). O value object `Horario.conflita_com` (dominio.py:39-41) expressa a sobreposição: `inicio < outro.fim and fim > outro.inicio`. Detectada a sobreposição, o serviço lança `ConflitodeAgendaError`.

3. **Que dependência precisaria mudar para substituir o armazenamento em memória, e qual camada deveria permanecer estável?**
   A injeção dos repositórios `InMemoria*` na construção de `AgendamentoServico` (main.py:52). A camada de negócios permaneceria estável porque depende dos contratos `RepositorioConsulta/Paciente/Medico` (dominio.py:92-128), não das implementações. A seção 9 da saída resume isso (OCP): trocar `InMemoria*` por `Postgres*` não altera o serviço.

## Condição alterada

Em `main.py`, seção 2, o horário da consulta mudou para `11:00–11:30` e o título da seção para "Agendando sem CONFLITO de horário". A hipótese: um intervalo sem colisão com as consultas da Dra. Ana (09:00–09:30 e 10:00–10:30) seria aceito em vez de retornar `409`.

## O que a saída revelou

Comparando `saida-antes.txt` e `saida-depois.txt`:

- Antes: `HTTP 409 CONFLICT → 'Dr(a). Dra. Ana Silva já tem consulta das 09:00 às 09:30.'`
- Depois: `HTTP 201 CREATED → {'id': 4, 'medico': 'Dra. Ana Silva', 'paciente': 'Lúcia Ferreira', 'horario': '11:00–11:30', 'status': 'agendada'}`

A consulta #4 apareceu na agenda do dia (seção 3, de 2 para 3 itens) e, depois de realizar a #1 e cancelar a #2, a agenda final (seção 7) saiu de `[]` para a #4. O `Horario.conflita_com` retornou falso contra as duas consultas da Dra. Ana: para a #2, `11:00 < 10:30` já é falso e derruba a conjunção; a varredura (`listar_por_medico`) não achou outro intervalo sobreposto. O agendamento passou sem alterar nenhuma camada.

## Responsabilidade arquitetural relacionada

A alteração testou a fronteira entre domínio e aplicação. `Horario.conflita_com` guarda a invariante de não sobreposição; `AgendamentoServico.agendar` chama essa regra antes de acionar o repositório e decide aceitar ou rejeitar o agendamento. O parsing do request e a formatação HTTP na apresentação não mudaram. O repositório em memória na infraestrutura não mudou. Só a camada de negócio moveu o resultado de `409` para `201`. Por isso a camada não vira sumidouro (figura 6): ela consulta a agenda do dia para decidir, e `conflita_com` é quem muda o resultado que o cliente recebe.
