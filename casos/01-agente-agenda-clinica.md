# Agente que marca na agenda real da clínica

> Projeto de cliente, feito na Arkom. Cliente sem nome por confidencialidade.
> Números medidos em setembro de 2026.

## O problema

Uma clínica odontológica recebia mensagens de pacientes a qualquer hora e só conseguia marcar em horário comercial. A agenda ficava no sistema de gestão da clínica (Clinicorp), e marcar errado ali tem custo real: paciente na porta sem horário, ou horário preso sem paciente.

O pedido: um agente que atende pelo WhatsApp 24h, tira dúvidas com os documentos da clínica e **grava a consulta de avaliação direto na agenda real**. O que o agente não resolve vai para uma fila de atendimento humano.

## O que foi construído

- Agente no WhatsApp com base de conhecimento da própria clínica.
- Integração de escrita com a agenda do Clinicorp.
- Fila de atendimento humano no painel, com motivo e resumo da conversa, e os botões Assumir e Devolver.
- Rotinas automáticas: uma reconcilia as reservas a cada 5 minutos e outra vigia o canal a cada minuto.

## Arquitetura

```mermaid
flowchart LR
    P[Paciente no WhatsApp] --> W[Entrada própria da clínica]
    W --> F[(Fila no banco)]
    F --> O[Orquestrador<br/>LLM + ferramentas]
    O <--> B[Base de conhecimento<br/>da clínica]
    O <--> A[Agenda real<br/>Clinicorp]
    O --> S{Supervisor<br/>de saída}
    S -- aprovado --> R[Resposta ao paciente]
    S -- barrado --> H[Fila humana no painel]
    C[Reconciliador<br/>a cada 5 min] --> A
    V[Vigia do canal<br/>a cada 1 min] --> W
```

## Decisões e o porquê

| Decisão | Por quê |
|---|---|
| Reserva com 4 estados: pendente, gravada, falhou, incerta | Uma resposta que demora não é sucesso nem falha. O agente nunca confirma ao paciente uma reserva que a agenda não confirmou |
| Sem tentativa cega depois de erro de tempo | Tentar de novo às cegas cria reserva duplicada na agenda real |
| Supervisor de saída em código | Barra preço que não está escrito no painel, link de pagamento, dado pessoal e confirmação falsa de agendamento, mesmo que o modelo tente |
| Telefone nunca identifica o paciente sozinho | Um número pode ser de outra pessoa da família |
| Peças novas, sem alterar o que outras empresas usam | A plataforma é compartilhada; a clínica ganhou entrada e funções próprias |
| Regras no painel, não no código | Horário de atendimento, duração e antecedência mudam sem nova publicação |
| Cancelar e remarcar ficaram de fora | Decisão de escopo: contato ativo traz risco de bloqueio do número e de LGPD |

## Como foi provado

- **582 testes no servidor e 21 no painel**, todos sem depender de rede.
- **4 rodadas de revisão de qualidade** antes da homologação.
- Migrações só de criação, com tempo máximo de bloqueio de 3 segundos e arquivo de reversão pronto.
- Homologação em produção com número de teste: o canal se configurou sozinho em cerca de 48 segundos, e as falhas encontradas no dia foram corrigidas no mesmo dia.

## Estado

Homologado em produção em 21/09/2026 com número de teste.

## Meu papel

Conduzi o projeto de ponta a ponta: escopo, arquitetura, revisão do que os agentes de IA entregaram, testes e publicação. A estimativa inicial de 37 a 52 horas foi corrigida para 100 a 140 horas quando a parte de segurança e LGPD entrou na conta, e esse número foi apresentado antes de começar.
