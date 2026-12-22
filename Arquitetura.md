# Arquitetura

O Nexotiva é um aplicativo desktop em camadas, escrito em Python, com banco de dados local. Esta página dá a visão geral. Os detalhes estão nos documentos indicados no fim.

```mermaid
flowchart TB
    UI["Apresentação<br/>PySide6 (Qt 6)"] -->|DTOs| APP["Aplicação<br/>serviços, autorização e casos de uso"]
    APP --> DOM["Domínio<br/>entidades, regras e cálculos"]
    APP --> REP["Infraestrutura<br/>repositórios SQLAlchemy 2"]
    REP --> DB[("SQLite em modo WAL")]
    APP --> SYNC["Sincronização<br/>pacotes .coopera-data"]
    APP --> BKP["Cópias<br/>.coopera-backup"]
```

## Camadas

| Camada | Pacote | Responsabilidade | Restrição |
|---|---|---|---|
| Apresentação | `coopera.presentation` | Telas, diálogos e formatação | Não acessa o banco nem contém SQL |
| Aplicação | `coopera.application` | Casos de uso, permissões e auditoria | Entrega DTOs à interface, nunca objetos do ORM |
| Domínio | `coopera.domain` | Regras de negócio e cálculos | Não depende de Qt nem de SQLAlchemy |
| Infraestrutura | `coopera.infrastructure` | Persistência, migrações e transporte | Converte modelos do banco em entidades |

## Decisões principais

| Decisão | Motivo |
|---|---|
| SQLite local em modo WAL | Dispensa servidor e tolera quedas de energia |
| `Decimal` em todos os valores monetários | Evita erros de ponto flutuante em somas e rateios |
| UUID v4 como chave primária | Permite criar registros em várias estações sem colisão |
| Exclusão lógica (`deleted_at`) | Preserva o histórico e permite propagar a inativação |
| Datas de registro em UTC | Mantém a ordem correta entre computadores |
| Auditoria na mesma transação | A alteração e seu registro são gravados juntos ou não são gravados |
| Troca por arquivos autenticados | Funciona sem rede e identifica adulteração |
| Conflitos resolvidos por uma pessoa | Nenhum dado é sobrescrito em silêncio |

## Tecnologias

Python 3.11 ou superior, PySide6, SQLAlchemy 2, Alembic, SQLite, openpyxl e cryptography. O executável para Windows é gerado com PyInstaller.

## Leitura complementar

- [Arquitetura do sistema](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/architecture.md)
- [Modelo de dados](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/data-model.md)
- [Princípios offline-first e sincronização](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/offline-first.md)
- [Mecanismos de reforço de segurança](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/SECURITY.md#5-mecanismos-de-reforço-hardening)
