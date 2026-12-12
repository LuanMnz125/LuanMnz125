# Agente vendedor com estoque ao vivo

> Projeto de cliente, feito na Arkom. Cliente sem nome por confidencialidade.
> Números medidos em setembro de 2026.

## O problema

Uma loja de calçados vendia pelo WhatsApp assim: o consultor mandava álbuns de fotos por numeração, o cliente devolvia um print, o consultor lançava o pedido no ERP (Bling) e alguém apagava a foto quando o estoque acabava. O catálogo era estático, então **o cliente escolhia produto que já tinha esgotado**.

O pedido: um agente que mostra só o que existe, manda as fotos certas e entrega a venda montada para o consultor fechar.

## O que foi construído

- Carga do catálogo do ERP: produtos, grade de variações, estoque e preço, com as fotos copiadas para armazenamento próprio.
- Busca no catálogo com prova literal: o agente só cita o que a busca devolveu.
- Conferência de estoque ao vivo no ERP antes de afirmar que tem.
- Passagem para o consultor com resumo estruturado da venda.
- Modo de vendas ligado por empresa e por número de WhatsApp.

## Arquitetura

```mermaid
flowchart LR
    C[Cliente no WhatsApp] --> W[Entrada]
    W --> F[(Fila própria<br/>do modo vendas)]
    F --> O[Orquestrador<br/>LLM + ferramentas]
    O <--> K[(Catálogo local)]
    O <--> E[ERP ao vivo<br/>estoque e preço]
    O --> S{Conferência<br/>de saída}
    S -- só o que é verdade --> R[Resposta + fotos]
    S -- venda montada --> V[Consultor humano]
    E -. sincronização a cada 1 min .-> K
```

## Decisões e o porquê

| Decisão | Por quê |
|---|---|
| "O modelo decide o que dizer. O código decide o que é verdade" | Produto, preço e estoque só vêm de ferramentas. Estoque nunca entra na base de conhecimento, porque muda a toda hora |
| Regra única de produto vendável: ativo, com estoque e com preço | Uma regra só, no banco, vale para a busca, para a foto e para a resposta |
| Um cliente único para o ERP, com limite de 2,5 chamadas por segundo | O limite documentado do ERP é 3. Passar dele derruba a integração de todos |
| Recurso atrás de uma chave, desligada por padrão | Ligado primeiro só na empresa piloto. Voltar atrás é desligar a chave |
| Camada paralela | As outras empresas da plataforma não sentem a mudança |
| Aviso do ERP validado por assinatura, sem repetir evento | Ninguém de fora consegue forjar uma mudança de estoque |
| Sem botão de lançar o pedido no ERP | Decisão do cliente: o consultor continua lançando à mão |

## Como foi provado

- Catálogo carregado com cerca de 1,7 mil produtos e **8.836 variações**, com estoque e preço conferidos 1 a 1 contra o ERP.
- **12 caminhos em que o agente poderia afirmar o que não tem foram fechados.** Cada um ganhou um teste que falha se a correção sair.
- **1.274 testes de funções e 544 da tela** em 30/09/2026.
- 11 migrações, cada uma com o seu arquivo de reversão e o seu arquivo de verificação.
- 176 commits em 17 dias, guiados por um documento de requisitos com 19 requisitos funcionais e 11 não funcionais.

## Estado

Em produção em modo de teste desde 28/09/2026, com um número de teste.

## Meu papel

Conduzi o projeto: documento de requisitos, arquitetura, decisões registradas, revisão das entregas dos agentes de IA e a publicação em etapas (banco primeiro, funções novas depois, orquestrador por último).
