# Regras de um banco multiempresa

> Prática interna da Arkom, em uso e atualizada até dezembro de 2026.

## O problema

Um único banco atende centenas de organizações e dezenas de soluções ao mesmo tempo, com funções de servidor que valem para todas. Nesse cenário, **uma mudança mal feita para um cliente pode afetar todos os outros**. Não dava para depender da memória de quem estava mexendo.

## O que foi construído

Um manual de operação, que os agentes de IA são obrigados a ler antes de qualquer escrita, com:

- regras de ouro do banco;
- 4 níveis de risco, cada um com o teste exigido;
- o passo a passo de publicação;
- um checklist de 15 itens;
- 18 incidentes catalogados, cada um ligado à regra que nasceu dele.

## Como o banco é organizado

```mermaid
flowchart TB
    L[Login] --> ORG[Organização<br/>vem do login, nunca do pedido]
    ORG --> RLS{Isolamento<br/>por organização}
    RLS --> S1[(Solução A)]
    RLS --> S2[(Solução B)]
    RLS --> S3[(Solução C)]
    ORG --> COFRE[Cofre de segredos<br/>por organização]
    ORG --> TRAVA[Trava do recurso<br/>nasce desligada]
    TRAVA -- desligada --> N[403]
    TRAVA -- ligada --> F[Função do servidor]
```

## Os 4 níveis de risco

| Nível | O que é | O que exige antes de ir ao banco |
|---|---|---|
| 0 | Só leitura | Nada. Há autonomia |
| 1 | Poucas linhas, com volta de 1 comando | Revisão do agente de dados |
| 2 | Tabela, regra de acesso ou função nova da própria solução | Revisão e teste num banco de ensaio em memória |
| 3 | Rotina agendada, cofre ou qualquer coisa compartilhada | Revisão e teste com Docker, que é apagado no fim |

## Decisões e o porquê

| Regra | Por quê |
|---|---|
| A organização vem do login, nunca do corpo do pedido | Quem monta o pedido não pode escolher de quem são os dados |
| Escrita só pelo servidor | Num banco com muitos clientes, permissão de escrita direta é um risco para todos |
| Segredo só no cofre, com o nome da solução na frente | A mesma chave genérica já servia a dezenas de organizações. O prefixo evita que uma solução leia a chave da outra |
| Recurso liberado por dado, com trava que nasce fechada | Liberar é mudar 1 linha. Na dúvida, a resposta é 403 |
| Peça nova em vez de alterar a compartilhada | Recurso novo ganha tabelas e funções novas. O que os outros usam não é tocado |
| O repositório não é a verdade do banco | Antes de mexer em algo que já existe: baixar o que está publicado, ver quem usa hoje e mostrar a evidência |
| Comando de criação com pré-condição que para | Se o cenário não é o esperado, o comando para sozinho em vez de seguir |
| Rotina agendada nunca leva o token no comando | O comando só chama a função. O token fica no cofre |

## De onde as regras vieram

Cada regra tem um incidente por trás. Um exemplo: publicar de novo uma função antiga, a partir da cópia de um cliente, faria toda organização nova nascer com uma conta indevida. Daí veio a regra de baixar o publicado e comparar antes de qualquer mudança.

## Meu papel

Sou o operador do banco. Escrevi e mantenho o manual, defino o nível de cada tarefa e só executo depois da revisão do agente de dados e do teste do nível.
