# Perfis de acesso

Cada pessoa entra com o próprio usuário e recebe um dos cinco perfis. O programa nega por padrão: o que não está liberado para o perfil fica bloqueado, também fora da tela.

## O que cada perfil pode fazer

**C** = consulta · **R** = consulta e registra · **—** = sem acesso

| Área | Administrador | Gestor | Financeiro | Técnico | Consulta |
|---|:---:|:---:|:---:|:---:|:---:|
| Cooperados | R | R | C | R | C |
| Produção | R | R | C | R | C |
| Recebimentos: registrar entrega | R | R | — | R | — |
| Recebimentos: conferir, recusar e estornar | R | R | — | — | — |
| Estoque | R | R | R | C | C |
| Vendas | R | R | R | — | C |
| Financeiro e custos | R | R | R | — | C |
| Relatórios e exportações | Sim | Sim | Sim | — | Sim |
| Registros particulares do cooperado | Sim | Sim | — | — | — |
| Auditoria: consultar | Sim | Sim | — | — | Sim |
| Auditoria: exportar | Sim | Sim | — | — | — |
| Sincronização: trocar arquivos e resolver conflitos | Sim | Sim | — | — | — |
| Sincronização: autorizar ou revogar computadores | Sim | — | — | — | — |
| Cópias de segurança: criar e restaurar | Sim | — | — | — | — |
| Cadastro de operadores | Sim | — | — | — | — |

O Técnico vê apenas as entregas que ele mesmo registrou.

## Recomendações

- **Uma conta por pessoa.** A auditoria só tem valor quando cada operador usa o próprio usuário.
- **Dois Administradores, no mínimo.** Um consegue redefinir a senha do outro.
- **Menor acesso possível.** Conselheiros fiscais e auditores costumam precisar só do perfil Consulta.
- **Inative quem saiu.** O acesso é bloqueado, e o histórico da pessoa é preservado.

## Senhas

- Mínimo de 10 caracteres. Uma frase fácil de lembrar funciona bem.
- Depois de 5 tentativas erradas em um minuto, o acesso fica bloqueado por até 1 minuto.
- A senha temporária entregue pelo Administrador precisa ser trocada no primeiro acesso.

Se um botão estiver apagado, pare o mouse sobre ele: a dica informa o motivo.
