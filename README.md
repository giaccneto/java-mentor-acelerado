# Professor Java — Treinamento Acelerado

Skill privada de mentor Java 17 e backend Spring Boot, com prática diária orientada por evidências, revisão dos próprios erros e conexão com a apostila da Kipper Academy.

## Começar no Codex na nuvem

1. Abra https://chatgpt.com/codex e selecione este repositório como ambiente/projeto.
2. Peça: **`$java-mentor-acelerado iniciar treino`**.
3. O Codex deve ler `.agents/skills/java-mentor-acelerado/SKILL.md` e `progresso/estado.md`.
4. Ao terminar, peça **`fechar sessão`**, revise a alteração proposta em `progresso/estado.md` e sincronize o commit/PR no `main`.

> A skill não garante disponibilidade em toda interface; se o Codex não a descobrir automaticamente, instrua-o explicitamente a ler `.agents/skills/java-mentor-acelerado/SKILL.md`.

## Em casa — Codex CLI

```powershell
git clone https://github.com/giaccneto/java-mentor-acelerado.git
cd java-mentor-acelerado
codex
```

O Codex CLI pode ler a skill deste repositório. Para estudar o código de outro projeto, abra o repositório desse projeto no Codex e, se necessário, instale/copiei a skill em `~/.agents/skills/java-mentor-acelerado` ou leia-a explicitamente neste projeto. A pasta `.agents/skills` deste repositório funciona no contexto deste repositório, não de todos os diretórios do computador.

Sempre execute `git pull` antes de estudar em outro ambiente; depois de revisar o registro atualizado, faça commit e `git push`. Alterações locais não sincronizam sozinhas.

## Comandos úteis
- `$java-mentor-acelerado iniciar treino`
- `$java-mentor-acelerado hoje 15 minutos`
- `$java-mentor-acelerado revisão rápida`
- `$java-mentor-acelerado corrigir código`
- `$java-mentor-acelerado modo prova`
- `$java-mentor-acelerado modo entrevista`
- `$java-mentor-acelerado fechar sessão`

## Arquivos
- `.agents/skills/java-mentor-acelerado/SKILL.md` — regras do professor.
- `references/trilha.md` — sequência e mapeamento da apostila.
- `references/metodo.md` — rubrica, revisões e método.
- `exercicios/banco.md` — desafios graduais, sem respostas prontas.
- `progresso/estado.md` — histórico de competência e próxima sessão.

## Apostila e aulas
O PDF **Apostila-Kipper-Academy.pdf** foi fornecido pelo aluno no ChatGPT; **não está incluído neste repositório**. O mapeamento do material está em `references/trilha.md`. Para consultar detalhes no Codex, anexe o PDF ao contexto da sessão ou disponibilize uma cópia onde a ferramenta possa lê-lo. Não afirmar leitura das aulas https://www.kipperacademy.com.br/aulas-passadas sem verificar o acesso.

## Segurança
Não adicione ao Git senhas de PostgreSQL, API keys, token do Trello, credenciais, dados privados de chamados nem arquivos .env. Não execute testes que criam cartões reais no Trello sem autorização.

## Objetivo
Desenvolver **autonomia comprovada**, não rapidez artificial: cada conceito exige uma implementação, teste e explicação em um segundo contexto.
