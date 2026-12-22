# Desenvolvimento e contribuição

Contribuições são bem-vindas em código, testes, documentação, acessibilidade e relatos de uso. As regras oficiais estão no [CONTRIBUTING](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/CONTRIBUTING.md).

## Formas de contribuir

| Contribuição | Como |
|---|---|
| Relatar um defeito | [Abra uma issue](https://github.com/leonardopequenoreis-wq/nexotiva/issues/new/choose) com versão, passos e resultado esperado |
| Começar pelo código | Veja as tarefas marcadas como [good first issue](https://github.com/leonardopequenoreis-wq/nexotiva/labels/good%20first%20issue) |
| Melhorar textos e guias | Envie um pull request para a pasta `docs/` |
| Relatar vulnerabilidade | Use o [canal privado](Segurança-e-privacidade#relatar-uma-vulnerabilidade), nunca uma issue |

> **Nunca envie dados reais.** Issues, capturas de tela, planilhas e testes devem usar somente dados fictícios.

## Preparar o ambiente

Siga o passo a passo de [Avaliação e instalação](Avaliação-e-instalação), sempre com uma pasta de dados separada.

## Antes de abrir o pull request

```powershell
ruff check .
.\.venv\Scripts\python.exe -B scripts\run_synthetic_tests.py
```

O executor de testes usa bases descartáveis e impede o acesso acidental a uma base real.

Confira também:

- a mudança trata de um único assunto;
- há um teste que falharia sem ela;
- valores monetários usam `Decimal`;
- telas não contêm SQL nem acesso direto ao banco;
- textos da interface estão em português claro;
- arquivos novos têm o cabeçalho de direitos autorais e a licença SPDX;
- o `CHANGELOG.md` foi atualizado, se o comportamento visível mudou.

## Como a mudança é aceita

```mermaid
flowchart LR
    A["Pull request"] --> B["Verificações<br/>automáticas"]
    B --> C["Revisão do<br/>mantenedor"]
    C --> D["Conversas<br/>resolvidas"]
    D --> E["Merge por rebase"]
```

A `main` é protegida e não aceita envio direto. Na primeira contribuição de uma pessoa, a execução automática depende da aprovação do mantenedor.

## Licença

O código é distribuído sob a [Licença Apache 2.0](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/LICENSE). Quem contribui mantém os direitos sobre o que escreveu e o licencia ao projeto nos mesmos termos. A interface usa PySide6, distribuído sob LGPLv3. Consulte o [NOTICE](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/NOTICE).

Leitura complementar: [guia de desenvolvimento](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/development.md).
