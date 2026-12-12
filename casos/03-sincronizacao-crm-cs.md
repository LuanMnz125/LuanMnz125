# Sincronização entre o CRM e a plataforma de sucesso do cliente

> Projeto interno da Arkom. Números medidos em outubro de 2026.

## O problema

A equipe de sucesso do cliente trabalha numa plataforma interna (carteira, jornada, tarefas, cancelamentos). A verdade sobre cada cliente fica no CRM. Alguém precisava **copiar à mão** cada cliente novo e cada mudança de etapa, e a primeira automação rodava num computador pessoal: com o computador desligado, a plataforma ficou 3 dias sem atualizar.

## O que foi construído

- Um robô que lê o CRM e deixa a plataforma igual a ele: clientes novos, etapa da jornada, notas e o quadro de cancelamentos.
- Um botão "Atualizar" na tela, que pede uma rodada na hora.
- Um carimbo na tela com o horário da última atualização.
- Depois, a mesma lógica foi levada para dentro do banco, como função agendada.

## Arquitetura

```mermaid
flowchart LR
    CRM[CRM] --> R[Robô<br/>sem acesso ao banco]
    R -- ação + dados --> P[Porta única<br/>confere chave e trava]
    P --> FX[Funções fixas<br/>no banco]
    FX --> DB[(Plataforma de CS)]
    T[Botão Atualizar] --> Q[(Fila de pedidos)]
    Q --> R
    DB --> H[Carimbo na tela]
```

## Decisões e o porquê

| Decisão | Por quê |
|---|---|
| O robô não tem credencial de banco | Se o servidor do robô for comprometido, ninguém alcança o banco. Ele só fala com uma porta, que aceita 13 ações fixas |
| A chave do robô fica no cofre, e o banco guarda só o resumo dela | Vazar o banco não vaza a chave |
| Trava que nasce fechada | Sem a trava ligada, a porta responde 403 e nada grava |
| Ensaio é o padrão | O robô só grava quando alguém desliga o modo ensaio |
| Botão por fila, e não por chamada direta | O banco não precisa guardar endereço nem chave do servidor do robô |
| Movimento manual é respeitado | A sincronização nunca desfaz o que uma pessoa mexeu à mão |
| Identificar cliente por código e documento, nunca só pelo nome | Nome parecido vai para revisão humana em vez de ligar cliente errado |

## Como foi provado

- **Troca de motor provada byte a byte.** Antes de assumir, o robô novo teve de gerar exatamente o mesmo comando que o motor antigo em 31 casos gravados.
- **100 de 100** no banco de ensaio para a migração principal; 28 testes do robô sem rede.
- Na etapa seguinte, **o teste com Docker achou 3 defeitos que os testes de unidade não pegaram**, todos corrigidos antes de publicar.
- A porta foi provada no ar: 401 sem credencial e 403 com a trava desligada.
- Desligar tudo leva 1 comando, que fica pronto antes da publicação.

## O que eu aprendi

A primeira versão dependia de um servidor a mais, que depois foi desligado. A versão que ficou roda dentro do próprio banco, com menos peças. O que carregou de uma versão para a outra sem retrabalho foram as regras: trava, porta única, ensaio como padrão e prova antes de trocar.

## Meu papel

Conduzi o projeto e sou o operador do banco: defino o plano, o agente de dados revisa cada comando de escrita, eu confiro a evidência e executo.
