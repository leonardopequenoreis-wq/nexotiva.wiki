# Avaliação e instalação

Ainda não há instalador publicado. Esta página mostra como avaliar o programa a partir do código-fonte, em uma pasta de dados separada e com dados fictícios.

> **Não use dados reais na avaliação.** Veja [Situação do projeto](Situação-do-projeto).

## Requisitos

| Item | Mínimo |
|---|---|
| Sistema | Windows 10 ou 11, 64 bits |
| Python | 3.11 ou superior, 64 bits |
| Memória | 2 GB (4 GB recomendados) |
| Espaço para o programa e a base | 150 MB, além do espaço do Python e das bibliotecas |
| Internet | Só para baixar o código e as bibliotecas |

## Passo a passo

Execute os comandos no PowerShell, na mesma janela e nesta ordem.

**1. Baixe o código e prepare o ambiente**

```powershell
git clone https://github.com/leonardopequenoreis-wq/nexotiva.git
cd nexotiva
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

**2. Escolha uma pasta de dados só para a avaliação**

```powershell
$env:COOPERA_DATA_DIR = "$HOME\nexotiva-avaliacao"
```

Essa configuração vale apenas para a janela aberta. Sem ela, o programa usa a pasta padrão, `%LOCALAPPDATA%\COOPERA`. **Repita este passo sempre que abrir uma nova janela**, para não misturar a avaliação com outra base.

**3. Crie o banco de dados**

```powershell
alembic upgrade head
```

**4. (Opcional) Carregue dados fictícios**

```powershell
python scripts/seed_data.py
```

Confira antes se o passo 2 foi feito nesta janela: o comando grava na base que estiver configurada.

**5. Abra o programa**

```powershell
python -m coopera.main
```

## Primeira abertura

Como a base ainda não tem operadores, aparece a tela **Configuração Inicial**:

1. informe o nome da cooperativa e do responsável;
2. escolha o nome de usuário, sem espaços;
3. crie uma senha com pelo menos 10 caracteres;
4. clique em **Criar Administrador e Iniciar**.

Essa pessoa passa a ser o **Administrador**. Cadastre um segundo Administrador logo depois: se o único esquecer a senha, não há como redefini-la.

## Encerrar a avaliação

Feche o programa e apague a pasta `nexotiva-avaliacao`, criada na sua pasta de usuário.

## Gerar o executável

Quem precisa testar sem Python instalado pode gerar o executável seguindo a seção [Empacotamento Windows](https://github.com/leonardopequenoreis-wq/nexotiva#empacotamento-windows-exe) do README.

## Atualizar uma instalação existente

Não abra a versão nova antes de fazer uma cópia de segurança. Siga o [roteiro de atualização](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/atualizacao.md) na ordem indicada.
