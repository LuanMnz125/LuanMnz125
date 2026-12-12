<p align="center">
  <img src="assets/hero-pt.svg" alt="Luan Menezes, AI Engineer: orquestração de agentes de IA" width="100%">
</p>

<p align="right"><sub><b>Português</b> · <a href="README.en.md">English</a></sub></p>

### Eu coloco IA para trabalhar dentro da empresa, não numa demonstração.

Sou Especialista em IA na equipe de produto da **Arkom**, em Florianópolis. Construo agentes que atendem e vendem pelo WhatsApp ligados aos sistemas reais do negócio (agenda, estoque, CRM). Construo também a estrutura que deixa isso rodar em produção com segurança: isolamento por empresa, trava para ligar e desligar, teste antes de cada mudança e caminho de volta.

Meu trabalho é **orquestração**. Eu dirijo um time de agentes de IA especializados (arquitetura, dados, qualidade, publicação), cada um com papel, regra e revisão. Eu defino o problema, divido em partes, cobro evidência e decido o que vai para produção.

## O que eu resolvo

| Se a empresa precisa de | O que eu entrego |
|---|---|
| Atender e qualificar clientes 24h no WhatsApp | Agente com base de conhecimento própria, que passa a conversa para a equipe na hora certa |
| Vender sem oferecer o que não tem | Agente que confere estoque e preço ao vivo no ERP antes de responder |
| Marcar horário sem erro | Agente que reserva na agenda real e nunca confirma o que não foi gravado |
| Parar de copiar dado entre sistemas | Sincronização automática, com auditoria e desligamento em 1 comando |
| Crescer sem um cliente afetar o outro | Banco multiempresa com isolamento, cofre de segredos e rito de publicação |

<p align="center">
  <img src="assets/fluxo-pt.svg" alt="Anatomia de um agente em produção: WhatsApp, fila, orquestrador com ferramentas, supervisor de saída e resposta" width="100%">
</p>

## Casos

| Caso | O problema | O que prova |
|---|---|---|
| [Agente que marca na agenda real da clínica](casos/01-agente-agenda-clinica.md) | Paciente escreve a qualquer hora e a clínica só marcava em horário comercial | 582 testes no servidor e 21 na tela; reserva com 4 estados; supervisor barra preço inventado e confirmação falsa |
| [Agente vendedor com estoque ao vivo](casos/02-agente-vendedor-estoque.md) | Catálogo em álbum de fotos oferecia produto esgotado | 8.836 variações conferidas 1 a 1 com o ERP; 12 caminhos de "afirmar o que não tem" fechados, cada um com teste |
| [Sincronização entre o CRM e a plataforma de sucesso do cliente](casos/03-sincronizacao-crm-cs.md) | A equipe copiava à mão o que mudava no CRM | Troca de motor provada byte a byte; 100 de 100 no banco de ensaio; o teste com Docker achou 3 defeitos que os testes de unidade não pegaram |
| [Regras de um banco multiempresa](casos/04-banco-multiempresa.md) | Centenas de organizações e dezenas de soluções no mesmo banco | 4 níveis de risco, cada um com o seu teste; checklist de 15 itens; 18 incidentes transformados em regra |

<sub>Casos feitos na Arkom, em equipe. Os clientes aparecem sem nome por confidencialidade. Os números são de testes e de carga, medidos na data indicada em cada caso.</sub>

## Como um recurso chega à produção

<p align="center">
  <img src="assets/metodo-pt.svg" alt="Sete passos: planejar, revisar, testar local, publicar desligado, provar a trava, ligar e conferir" width="100%">
</p>

1. **Planejar:** escopo, riscos e o que fica de fora, antes de qualquer código.
2. **Revisar:** um agente de dados e um de qualidade revisam o plano e o código.
3. **Testar local:** a mudança roda num banco de ensaio, nunca primeiro em produção.
4. **Publicar desligado:** o recurso sobe com a trava da empresa fechada.
5. **Provar a trava:** sem login a resposta é 401; com a trava desligada, 403.
6. **Ligar:** primeiro com 1 registro.
7. **Conferir:** contagem antes e depois, e o comando de volta sempre pronto.

## Princípios

- **O modelo decide o que dizer. O código decide o que é verdade.** Preço, estoque e horário só saem de ferramentas, nunca da memória do modelo.
- **Recurso novo nasce desligado.** Cada empresa tem a sua trava, e desligar leva 1 comando.
- **Peça nova em vez de mexer no que já funciona para os outros.**
- **Falha silenciosa vira alerta.** Fila parada e canal desconectado avisam sozinhos.
- **O que não foi provado, eu digo que não foi provado.**
- **Contas, chaves e servidores são do cliente.** Eu entrego o caminho, sem prender ninguém.

## Ferramentas

**IA:** Claude Code e times de agentes, OpenAI, Gemini, Anthropic, RAG com base de conhecimento por cliente
**Dados e servidor:** Supabase (Postgres, RLS, Edge Functions, pg_cron), TypeScript, Python
**Canais e integrações:** WhatsApp (API oficial e Evolution API), Bling, Clinicorp, Pipedrive
**Qualidade:** Vitest, Playwright, PGlite, Docker

## Contato

Instagram: [@luanmenezes.ia](https://www.instagram.com/luanmenezes.ia)
