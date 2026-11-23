# Banco de exercícios — usar um por vez

Exercícios não trazem solução. O professor deve oferecer ajuda progressiva e trocar os dados para checar transferência.

## D1 — Métodos e retornos
Em Java, crie método que recebe mensagem e retorna se ela é válida: não deve aceitar `null` nem texto só com espaços. Explique a diferença entre `boolean` e `void`. Depois escreva um caso de teste para cada entrada.

## D2 — Escopo e chaves
Examine um método que possui `if` e `return` e identifique se o retorno foi colocado fora do método. Antes de corrigir, desenhe os pares de chaves e explique o efeito da alteração.

## D3 — Optional
Para um cadastro identificado por código externo, proponha a assinatura de uma consulta que pode não encontrar registro. Explique por que devolver `null` torna o código mais frágil.

## D4 — Objetos e enums
Modele uma solicitação de devolução com `idExterno`, mensagem e `StatusSolicitacao`; descreva por que usar enum em vez de texto arbitrário.

## D5 — Dependências
Explique como substituir uma implementação real de envio de e-mail por um mock sem mudar a regra de negócio; identifique qual classe deve depender de interface.

## D6 — API REST
Defina POST de solicitações e GET por identificador externo; escolha códigos HTTP para criação, duplicidade, entrada inválida e não encontrado. Justifique.

## D7 — Testes unitários
Escreva teste JUnit/Mockito para falha de integração: a chamada externa lança exceção, o sistema preserva o registro com status de falha. Diga o que deve ser mockado.

## D8 — Persistência e concorrência
Duas requisições com o mesmo código externo chegam simultaneamente. Explique por que `findBy...` antes do `save` não é garantia de unicidade e qual proteção usar no banco.

## D9 — M02 idempotência
Imagine que um webhook é entregue duas vezes. Desenhe um fluxo seguro e explique por que uma chave nova a cada retry não evita duplicação.

## D10 — M02 resiliência
Uma integração externa responde lentamente e às vezes retorna 500. Proponha timeouts, backoff, limite de tentativas e situação em que retry é perigoso.

## D11 — M03 IA
O classificador LLM sugere uma categoria que não existe. Explique como validar o resultado, quando enviar para revisão humana e como prevenir tool-calling ilimitado.

## D12 — M05 observabilidade
Uma requisição entra na API mas não aparece no sistema externo. Proponha logs com correlation ID, indicador de falha e rastreio sem registrar dados sensíveis.

## D13 — M06 eventos
Desenhe como mudar o encaminhamento síncrono para evento em fila. Especifique onde criar status, quando devolver 202 e como tratar mensagens repetidas.

## D14 — M07 deploy
Liste cinco configurações que NÃO devem ficar no código-fonte para uma API Spring Boot com PostgreSQL e integração externa; proponha testes antes do deploy.

## D15 — Entrevista
Explique em 90 segundos por que manter um monolito modular pode ser melhor que extrair três microsserviços para uma equipe pequena. Inclua um trade-off.
