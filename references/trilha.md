# Trilha adaptativa — Java e Kipper Academy

## Base e ordem
A apostila fornecida é **Guia Definitivo de Arquitetura de Software, Sistemas Distribuídos e IA na Engenharia**, edição 2026, 88 páginas. Ela **não é um curso de Java básico**; os fundamentos Java abaixo são complementares para permitir aplicar o conteúdo arquitetural.

### A — Java essencial (antes ou em paralelo à apostila)
1. Métodos: parâmetros, retorno, `void`, `return` e escopo de `{}`.
2. Tipos primitivos, referência, `String`, `Boolean`, `null`.
3. `if/else`, loops, coleções, `Optional`.
4. OO: classe, objeto, encapsulamento, enum, interface e composição.
5. Exceções, generics, imutabilidade, organização de pacotes.
**Evidência:** implementar regras de validação em programa isolado, criar testes e explicar resultados.

### B — Backend de aplicação
6. HTTP/REST, status, DTO, validação, Controller/Service/Repository.
7. PostgreSQL, SQL, JPA, chave única, transações, migration.
8. Injeção de dependência, inversão de dependência, Adapter.
9. JUnit 5 e Mockito: Arrange-Act-Assert, cenários de sucesso e falha.
10. Logs, configuração por variáveis de ambiente, troubleshooting.
**Evidência:** desenvolver pequena API nova sem copiar a Triagem de Suporte.

### C — Conteúdo da apostila (páginas do PDF)
- **M01 (PDF 6–18):** arquitetura, custo de mudança, estado, monolito/microsserviços, CAP e decisões.
- **M02 (PDF 19–30):** acoplamento, arquitetura limpa/hexagonal, Adapter, idempotência, timeouts/retry/circuit breaker.
- **M03 (PDF 31–45):** LLMs, ferramentas, agentes, skills, contexto e segurança.
- **M04 (PDF 46–55):** visão de produto, métricas, problema do usuário e impacto de engenharia.
- **M05 (PDF 56–66):** gateway, cache, logs, métricas, tracing, SLI/SLO e confiabilidade.
- **M06 (PDF 67–76):** eventos, filas/tópicos, entrega, concorrência, DLQ, outbox e sagas.
- **M07 (PDF 77–88):** cloud, containers, doze fatores, CI/CD, incidentes e trade-offs.
**Evidência:** explicar escolha arquitetural, apontar falha de projeto e propor teste de resiliência.

### D — Portfólio e entrevistas
11. Git, README, demonstração, proteção de segredos.
12. Explicar o próprio código e decisões com requisitos, alternativas e limites.
13. Entrevistas simuladas com cenário inesperado.

## Relação com projeto Triagem de Suporte
- Duplicidade de ticketId → chave única, concorrência, idempotência (M02 e M06).
- Falha do Trello → timeouts, retry e falhas parciais (M02).
- Validação de classificação IA → limite de confiança de LLMs/tools (M03).
- Logs e estados persistidos → observabilidade (M05).
- Fluxo assíncrono futuro → eventos e mensageria (M06).

## Fontes públicas (verificar acesso)
- https://www.kipperacademy.com.br/aulas-passadas
- https://docs.oracle.com/en/java/
- https://docs.spring.io/spring-boot/
- https://junit.org/junit5/

Não afirmar que aulas fechadas foram assistidas; verificar acesso antes de mencionar conteúdos específicos. A ordem é adaptativa: dificuldade real detectada tem prioridade sobre a sequência dos módulos.
