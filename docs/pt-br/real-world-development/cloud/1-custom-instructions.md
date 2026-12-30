---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os arquivos de instrução permitem que o Copilot entenda não apenas o que você deseja fazer, mas também como deseja que seja feito.

Nesta atividade, você:

- explorará como instruções específicas do repositório e arquivos com escopo por caminho chegam ao Copilot;
- adicionará um novo padrão global ao `.github/copilot-instructions.md`.

## Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot para melhorar a relevância das sugestões e mudanças. Há dois tipos principais:

- `.github/copilot-instructions.md` aplica orientações gerais a todas as solicitações do repositório;
- `.github/instructions/*.instructions.md` fornece orientação específica por linguagem, tipo de arquivo ou tarefa.

Adicione abaixo da seção **Code formatting requirements** as seguintes regras:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Confirme e mescle a alteração na branch principal antes de atribuir issues ao agente de nuvem.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
