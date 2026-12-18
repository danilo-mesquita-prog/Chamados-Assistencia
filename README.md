# Chamados de Assistência Técnica — Flask + SQLite

Aplicação web local para abrir, atender e acompanhar chamados de assistência técnica.

## Tecnologias

- Python 3.10 ou superior (recomendado Python 3.12).
- Flask 3.
- Jinja templates com herança de `base.html`.
- SQLite (`sqlite3` da biblioteca padrão).
- Werkzeug para hash e verificação de senhas.
- Pytest para testes automatizados.

## Instalação no Windows

Abra o terminal dentro da pasta do projeto:

```powershell
py -m pip install --user -r requirements.txt
```

Configure uma chave secreta para a sessão. No PowerShell:

```powershell
$env:CHAMADOS_SECRET_KEY = "uma-chave-local-longa-e-aleatoria"
```

Crie o banco e os dados de demonstração:

```powershell
py popular.py
```

Inicie o sistema:

```powershell
py app.py
```

Abra no navegador:

http://127.0.0.1:5000

O banco `instance/chamados.db` será criado automaticamente.

## Usuários de demonstração

| Perfil | Usuário | Senha |
|---|---|---|
| Solicitante | `ana` | `ana123` |
| Solicitante | `carla` | `carla123` |
| Técnico | `bruno` | `bruno123` |
| Técnico | `diego` | `diego123` |

As senhas são somente para demonstração em aula. O banco guarda hashes gerados com Werkzeug, nunca as senhas em texto puro.

## Como usar

1. Entre como `ana` e abra um chamado com título, descrição e prioridade.
2. Consulte o chamado e seu histórico.
3. Saia e entre como `bruno`.
4. Atribua o responsável técnico.
5. Avance o status: Aberto → Em atendimento → Resolvido → Fechado.
6. Acrescente observações em cada avanço.
7. Consulte o painel com contadores por status e chamados urgentes em andamento.

## Gerar executável Windows (.exe)

O ZIP inclui `gerar_executavel_windows.bat`. Em um computador Windows com Python instalado:

1. Instale as dependências ou execute diretamente o arquivo BAT.
2. Dê dois cliques em `gerar_executavel_windows.bat`.
3. O PyInstaller criará `dist/ChamadosAssistencia.exe`.

O executável inicia o servidor local. Depois de executá-lo, acesse `http://127.0.0.1:5000` no navegador. Mantenha a janela do terminal aberta enquanto usar o sistema.

**Importante:** executáveis Windows precisam ser empacotados no Windows. Este pacote contém o projeto pronto e o script de geração do `.exe`; o arquivo `.exe` não é gerado neste ambiente Linux. Para uso real, configure uma chave secreta própria e altere as senhas de demonstração.

## Testes automatizados

Instale pytest e execute:

```powershell
py -m pytest
```

Os testes verificam login, logout, proteção de rotas, isolamento dos chamados por solicitante, permissões de técnico, atribuição, avanço de status, busca e painel.

## Estrutura

```text
Chamados_Assistencia_Tecnica/
├── app.py
├── popular.py
├── requirements.txt
├── executar_windows.bat
├── popular_windows.bat
├── gerar_executavel_windows.bat
├── chamados_app/
│   ├── __init__.py
│   ├── banco.py
│   ├── seguranca.py
│   ├── auth.py
│   ├── chamados.py
│   ├── painel.py
│   ├── static/estilo.css
│   └── templates/
│       ├── base.html
│       ├── auth/login.html
│       ├── painel/index.html
│       └── chamados/
└── tests/
```

## Requisitos de segurança atendidos

- Senhas armazenadas com hash Werkzeug.
- Sessão protegida por chave secreta lida de variável de ambiente.
- Rotas protegidas por login e perfil.
- Solicitante consulta somente os próprios chamados.
- Técnicos são os únicos que atribuem responsáveis e avançam status.
- SQL parametrizado nas consultas que recebem dados.
- Templates Jinja escapam automaticamente texto inserido pelo usuário.
- Conexão SQLite reutilizada durante a requisição e fechada ao final.
- Alterações de status e atribuições entram no histórico com data e hora.

## Observação sobre CSRF

O projeto implementa os requisitos obrigatórios do enunciado. Para implantação pública, adicione proteção CSRF com Flask-WTF, HTTPS, política de senhas e configuração segura de produção.
