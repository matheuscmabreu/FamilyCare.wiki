# Implementação do Teste — Robot Framework + SeleniumLibrary

## Tela testada

Tela de Cadastro de Idoso — `http://localhost:5000/idosos/novo`

## Ferramenta

- Robot Framework 7.4.2
- SeleniumLibrary 6.9.0
- Navegador: Firefox

## Arquivo de teste

O script completo está disponível no repositório:

[tests/robot/idosos.robot](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/idosos.robot)

## Comando de execução

```bash
robot --outputdir tests/robot/results/idosos tests/robot/idosos.robot
```

## Estrutura do teste

### Settings

```robot
*** Settings ***
Library           SeleniumLibrary
Library           ${CURDIR}/firefox_options.py

Suite Setup       Abrir navegador e logar
Suite Teardown    Fechar navegador
Test Setup        Acessar tela de cadastro de idoso
```

### Casos de Teste

```robot
*** Test Cases ***
CT01 - Cadastro de idoso com dados validos
    E informa o nome              Joaquim Pereira
    E informa a data de nascimento    1950-03-15
    Quando clicar em Cadastrar
    Entao deve exibir mensagem      Joaquim Pereira
    Entao deve exibir mensagem      cadastrado com sucesso

CT02 - Cadastro de idoso sem nome
    E informa a data de nascimento    1950-03-15
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    nome

CT03 - Cadastro de idoso sem data de nascimento
    E informa o nome              Joaquim Pereira
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    data_nascimento
```

### Keywords

```robot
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

Entao o cadastro nao deve ser concluido
    Location Should Contain    /idosos/novo

Entao o campo deve estar invalido
    [Arguments]    ${id_campo}
    ${valido}=    Execute Javascript    return document.getElementById('${id_campo}').checkValidity();
    Should Be Equal    ${valido}    ${False}
```

> **Observação técnica:** o campo de data (`<input type="date">`) é preenchido via JavaScript porque inputs do tipo *date* sempre armazenam o valor em formato ISO (`yyyy-mm-dd`), independentemente do idioma do navegador — isso torna o teste confiável em qualquer locale.
