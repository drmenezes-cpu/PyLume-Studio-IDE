PyLume Studio

Seu conhecimento. Seu código. Sua evolução.

PyLume Studio é uma IDE Python completa, em português brasileiro, feita para
Windows 10 e 11. Funciona totalmente offline, usa apenas a biblioteca padrão
do Python (Tkinter/ttk) e foi pensada para quem está aprendendo a programar
tanto quanto para quem já programa.

Desenvolvido por Elenildo Menezes da Silva.


Software livre e gratuito (freeware / código aberto) — licença MIT.


Sem telemetria, sem login, sem internet obrigatória.


Sem dependências de terceiros para executar (apenas o Python instalado).


Instalador .exe para Windows, além do código-fonte completo.


Destaques


Recurso

O que faz

Editor profissional

Abas, números de linha, realce de sintaxe, autocompletar, assinaturas, auto-pares, indentação automática, busca/substituição, ir para linha


Execução real

Executa o arquivo, a seleção, um trecho ou uma célula com o Python do computador

Células # %%

Estilo notebook, com kernel persistente (variáveis continuam entre células)


Depurador visual

Breakpoints, continuar, passo a passo, entrar/sair da função, pilha e variáveis


Terminal integrado

Comandos reais do Windows, histórico e saída ao vivo

Bibliotecas (pip)

Instala, remove e atualiza pacotes do PyPI de dentro da IDE, com suporte a wheels e requirements.txt offline

Projetos e arquivos

Criar/abrir projetos, explorador, importar, exportar ZIP


Salvamento seguro

Autosave, recuperação após fechar, backup e confirmações


Aprendizagem


50 desafios, 15 lições, 6 modelos, 16 tópicos de manual, glossário com 86 termos, modo estudante


Analisador de código


Diagnósticos com explicações em português e dicas de correção


Painel Sistema


Uso de memória, disco, versão do Python e pacotes instalados ao vivo


Acessibilidade

3 temas (Escuro, Meia-noite, Claro), zoom de fonte, atalhos personalizáveis


Início rápido

Opção 1 — Instalador (recomendado para uso)


Execute PyLumeStudio-Setup.exe.

Siga o assistente e abra o PyLume Studio pelo atalho criado.

Na primeira execução, o editor já abre com um exemplo comentado.


O instalador já traz a IDE pronta. Para executar seus programas, o
computador precisa do Python 3.10 ou superior instalado (a IDE detecta
automaticamente; também é possível informar o caminho nas Configurações).

Opção 2 — Código-fonte

Requisito: Python 3.10 ou superior instalado (marque “Add Python to PATH”).

cd "PyLume Studio"
python main.py

Ou dê duplo clique em PyLume Studio.pyw para abrir sem a janela de console.


Consulte docs/MANUAL.md para o manual passo a passo e
docs/REQUISITOS.md para os requisitos completos.


Estrutura do projeto

PyLume Studio/
├─ main.py                 # ponto de entrada com console
├─ PyLume Studio.pyw       # ponto de entrada sem console (Windows)
├─ pylume/                 # código-fonte do aplicativo
│  ├─ interface.py         # janela principal, layout e ações
│  ├─ editor.py            # editor de código e barra de busca
│  ├─ syntax_highlighter.py
│  ├─ autocomplete.py
│  ├─ python_executor.py   # execução de arquivos/trechos
│  ├─ kernel_manager.py    # kernel persistente para células
│  ├─ debugger.py          # depurador visual (bdb)
│  ├─ terminal.py
│  ├─ file_manager.py
│  ├─ project_manager.py
│  ├─ package_manager.py   # integração real com pip
│  ├─ code_analyzer.py
│  ├─ glossary.py / glossary_data.py
│  ├─ student_mode.py
│  ├─ documentation.py
│  ├─ keyboard_shortcuts.py
│  ├─ dialogs.py
│  ├─ content.py           # lições, modelos, textos e dicas
│  ├─ settings.py
│  ├─ database.py
│  ├─ system_info.py
│  ├─ themes.py / widgets.py / icon_manager.py
│  ├─ resources/           # workers, desafios e documentação de sintaxe
│  └─ assets/              # ícone e logotipos
├─ examples/               # programas de exemplo
├─ templates/              # modelos prontos
├─ docs/                   # manual, requisitos, licença, construção
├─ installer/              # scripts do instalador e do .exe
└─ tests/                  # testes automatizados


Requisitos resumidos




Windows 10 (64 bits) ou Windows 11


Python 3.10+ (testado em Python 3.15)


150 MB de espaço livre; 4 GB de RAM recomendados


Resolução mínima 1180 × 720

Detalhes em docs/REQUISITOS.md.


Bibliotecas de terceiros

O PyLume Studio não precisa de bibliotecas externas para funcionar. Ainda
assim, você pode instalar pacotes do PyPI (por exemplo requests, pandas,
matplotlib) pelo menu Ferramentas → Bibliotecas Python (pip). Há instruções
para uso com internet, para instalar a partir de um arquivo .whl e para
trabalhar offline usando requirements.txt e --no-index.
Veja docs/BIBLIOTECAS.md.


Construir o .exe e o instalador

O repositório inclui os scripts prontos em installer/. Em resumo:

python -m pip install pyinstaller
powershell -ExecutionPolicy Bypass -File installer\build_exe.ps1

Isso gera dist\PyLumeStudio\PyLumeStudio.exe. Para gerar o instalador, compile
installer\PyLumeStudio.iss com o Inno Setup
(ou rode installer\build_installer.ps1). Passo a passo completo em
docs/CONSTRUCAO.md.


Licença e créditos




Licença: MIT — use, estude, modifique e distribua livremente, mantendo o
aviso de copyright. Veja LICENSE e docs/LICENCA.md.


Autor / desenvolvedor: Elenildo Menezes da Silva.


© 2026 Elenildo Menezes da Silva.

Este é um projeto open source / freeware: o código-fonte acompanha o
aplicativo e pode ser auditado, estudado e reutilizado.
