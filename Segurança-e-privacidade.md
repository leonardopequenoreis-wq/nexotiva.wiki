# Segurança e privacidade

O Nexotiva guarda dados pessoais e financeiros. Esta página resume o que o programa protege e o que depende da cooperativa. A referência completa é a [política de segurança](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/SECURITY.md).

## O que o programa faz

- **Não se comunica pela rede.** Nenhum dado é enviado aos autores ou a terceiros.
- **Controla o acesso** por usuário, senha e [perfil](Perfis-de-acesso).
- **Registra as alterações** na trilha de auditoria, com autor, data e valores de antes e depois.
- **Protege as senhas** com `scrypt`. Elas não são guardadas em texto.
- **Verifica cópias e pacotes** antes de aceitá-los e identifica alterações.
- **Mascara CPF, CNPJ, senhas e chaves** no registro técnico de erros.

## O que cabe à cooperativa

| Cuidado | Por quê |
|---|---|
| Uma conta do Windows para cada pessoa | Quem usa a mesma conta do Windows consegue ler a pasta de dados |
| BitLocker ativado | A base em uso não é cifrada pelo programa. O BitLocker protege o disco em caso de roubo |
| Base no disco do computador | Pendrives e pastas de rede não oferecem a mesma proteção |
| Tela bloqueada ao se afastar (Windows + L) | Evita o uso indevido da sessão aberta |
| [Frase-senha nas cópias](Cópias-de-segurança#proteção-com-frase-senha) | Sem ela, quem encontrar o pendrive lê os dados |
| Cuidado com relatórios e planilhas | PDF, CSV e XLSX saem sem cifra |

Passo a passo: [como proteger os dados no computador](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/seguranca_do_computador.md).

## LGPD

O programa oferece recursos que ajudam no cumprimento da Lei nº 13.709/2018, como controle de acesso, auditoria e pseudonimização. **Usar o Nexotiva não torna a cooperativa automaticamente adequada à lei.** Definir finalidade, base legal, prazo de guarda e atendimento aos titulares continua sendo responsabilidade da cooperativa.

## Dados para pesquisa

A exportação para pesquisa troca nome e CPF por pseudônimos exclusivos daquela extração. Ela **não garante anonimato**: em comunidades pequenas, a combinação de datas, produtos e volumes pode permitir identificar alguém. Antes de compartilhar:

1. obtenha a autorização da cooperativa e, quando exigida, a aprovação do comitê de ética;
2. exporte somente o período necessário;
3. combine por escrito quem terá acesso, por quanto tempo e para qual finalidade.

## Relatar uma vulnerabilidade

**Não abra uma issue pública.** Use o canal privado [Report a vulnerability](https://github.com/leonardopequenoreis-wq/nexotiva/security/advisories/new). A primeira resposta é dada em até 14 dias. Relatos em português e em inglês são aceitos.
