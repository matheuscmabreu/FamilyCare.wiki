# Implementação do Teste de Interface — Cadastro de Idoso

## Ferramenta

Robot Framework + SeleniumLibrary + Firefox

## Arquivo de teste

`tests/robot/idosos.robot`

## Código de implementação

```robot
*** Settings ***
Documentation     Teste de interface (front-end) do Cadastro de Idoso (RF-03).
...               Tecnicas: Particionamento de Equivalencia, BVA e Tabela de Decisao.
...               Ferramentas: Robot Framework + SeleniumLibrary + Firefox.
Library           SeleniumLibrary
Library           ${CURDIR}/firefox_options.py

Suite Setup       Abrir navegador e logar
Suite Teardown    Fechar navegador
Test Setup        Acessar tela de cadastro de idoso

*** Variables ***
${BASE}                 http://localhost:5000
${URL_LOGIN}            ${BASE}/auth/login
${URL_LOGOUT}           ${BASE}/auth/logout
${URL_NOVO_IDOSO}       ${BASE}/idosos/novo

${EMAIL_LOGIN}          maria@helpage.com
${SENHA_LOGIN}          123456

${INPUT_EMAIL}          name=email
${INPUT_SENHA}          name=senha
${INPUT_NOME}           name=nome
${INPUT_DATA}           id=data_nascimento
${BOTAO_SUBMIT}         css=button[type=submit]

${VELOCIDADE}           1s

*** Test Cases ***
CT-PE-01 - Cadastro de idoso com dados validos
    [Documentation]    P1+P3: nome e data validos -> idoso cadastrado com sucesso.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    1948-07-22
    Quando clicar em Cadastrar
    Entao deve exibir mensagem        Ana Souza
    Entao deve exibir mensagem        cadastrado com sucesso

CT-PE-02 - Cadastro sem nome
    [Documentation]    P2: nome vazio -> navegador bloqueia envio; permanece na tela.
    E informa a data de nascimento    1948-07-22
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    nome

CT-PE-03 - Cadastro sem data de nascimento
    [Documentation]    P4: data vazia -> navegador bloqueia envio; permanece na tela.
    E informa o nome                  Ana Souza
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    data_nascimento

CT-BVA-01 - Data de nascimento um dia antes de hoje
    [Documentation]    BVA: data 2026-06-04 (ontem) deve ser aceita.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    2026-06-04
    Quando clicar em Cadastrar
    Entao deve exibir mensagem        cadastrado com sucesso

CT-BVA-02 - Data de nascimento igual a hoje
    [Documentation]    BVA: data 2026-06-05 (hoje) deve ser aceita.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    2026-06-05
    Quando clicar em Cadastrar
    Entao deve exibir mensagem        cadastrado com sucesso

CT-BVA-03 - Data de nascimento no futuro
    [Documentation]    BVA: data 2026-06-06 (amanha) deve ser rejeitada.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    2026-06-06
    Quando clicar em Cadastrar
    Entao deve exibir mensagem de erro    Data de nascimento não pode estar no futuro

CT-TD-01 - Nome e data preenchidos sem data futura
    [Documentation]    TD: todos os campos validos -> cadastro concluido.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    1948-07-22
    Quando clicar em Cadastrar
    Entao deve exibir mensagem        cadastrado com sucesso

CT-TD-02 - Nome vazio com data preenchida
    [Documentation]    TD: nome ausente -> bloqueio pelo HTML5.
    E informa a data de nascimento    1948-07-22
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    nome

CT-TD-03 - Nome preenchido sem data
    [Documentation]    TD: data ausente -> bloqueio pelo HTML5.
    E informa o nome                  Ana Souza
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    data_nascimento

CT-TD-04 - Data de nascimento futura
    [Documentation]    TD: data futura -> erro do servidor.
    E informa o nome                  Ana Souza
    E informa a data de nascimento    2026-06-06
    Quando clicar em Cadastrar
    Entao deve exibir mensagem de erro    Data de nascimento não pode estar no futuro

*** Keywords ***
Abrir navegador e logar
    ${options}=    Get Firefox Options
    Create Webdriver    Firefox    options=${options}
    Maximize Browser Window
    Set Selenium Speed    ${VELOCIDADE}
    Go To    ${URL_LOGIN}
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text       ${INPUT_EMAIL}    ${EMAIL_LOGIN}
    Input Password   ${INPUT_SENHA}    ${SENHA_LOGIN}
    Click Button     ${BOTAO_SUBMIT}
    Wait Until Page Contains    Olá    timeout=5s

Fechar navegador
    Close Browser

Acessar tela de cadastro de idoso
    Go To    ${URL_NOVO_IDOSO}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s

E informa o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a data de nascimento
    [Arguments]    ${data_iso}
    Execute Javascript
    ...    document.getElementById('data_nascimento').value = '${data_iso}';
    ...    document.getElementById('data_nascimento').dispatchEvent(new Event('input'));

Quando clicar em Cadastrar
    Click Button    ${BOTAO_SUBMIT}

Entao deve exibir mensagem
    [Arguments]    ${mensagem}
    Wait Until Page Contains    ${mensagem}    timeout=5s

Entao deve exibir mensagem de erro
    [Arguments]    ${mensagem}
    Wait Until Page Contains    ${mensagem}    timeout=5s

Entao o cadastro nao deve ser concluido
    Location Should Contain    /idosos/novo

Entao o campo deve estar invalido
    [Arguments]    ${id_campo}
    ${valido}=    Execute Javascript    return document.getElementById('${id_campo}').checkValidity();
    Should Be Equal    ${valido}    ${False}
```
