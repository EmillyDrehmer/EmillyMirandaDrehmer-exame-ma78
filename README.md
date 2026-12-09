# EmillyMirandaDrehmer-exame-ma78


Objetivo da aplicação:
Tem como objetivo consumir uma api de dados meteorologicos simulados de jaragua do sul para obtenção de nota.

Descrição resumida da arquitetura:

>api-consumo
    >.venv
    >api-meteorologica-offline
        >.venv
        >app
        .gitignore
        README.md
        requirements.txt
    >EmillyMirandaDrehmer-exame-ma78
        __pycache__
        consumidor_api.py
        frontend.py
        README.md
    .gitignore
    requirements.txt

Tecnologias e bibliotecas utilizadas:

 - comando para instalação das bibliotecas:

 python -m pip install requests streamlit pandas

 - requests
 - streamlit 
 - pandas

Requisitos para execução:
Para executar você deve abrir o vsCode, clonar o repositorio https://github.com/EmillyDrehmer/EmillyMirandaDrehmer-exame-ma78.git, apos a clonagem deve provisionar o ambiente virtual com os seguintes comandos:

 - Para criar o ambiente virtual:
python -m venv .venv
- Para ativá-lo no PowerShell:
.\.venv\Scripts\Activate.ps1
- Para verificar o interpretador Python utilizado:
python --version
python -m pip --version

Apos a configuração do ambiente virtual, deve-se instalar as bibliotecas requests, streamlit e pandas com o seguinte comando: 
python -m pip install requests streamlit pandas

Endereço da API meteorológica utilizada:
http://127.0.0.1:8000/v1/forecast

Comando de inicialização da interface:
python -m streamlit run frontend.py


