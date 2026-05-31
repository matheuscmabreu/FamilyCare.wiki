# Implementação do Teste — Robot Framework + SeleniumLibrary

## Tela testada

Tela de Cadastro de Medicamento — `http://localhost:5000/medicamentos/novo`

## Ferramenta

- Robot Framework 7.4.2
- SeleniumLibrary 6.9.0
- Navegador: Firefox

## Arquivo de teste

O script completo está disponível no repositório:

[tests/robot/medicamentos.robot](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/medicamentos.robot)

## Comando de execução

```bash
robot --outputdir tests/robot/results/medicamentos tests/robot/medicamentos.robot
```

## Estrutura do teste

### Settings

```robot
*** Settings ***
Library           SeleniumLibrary
Library           ${CURDIR}/firefox_options.py

Suite Setup       Abrir navegador e logar
Suite Teardown    Fechar navegador
Test Setup        Acessar tela de cadastro de medicamento
```

### Casos de Teste

```robot
*** Test Cases ***
CT01 - Cadastro de medicamento com dados validos
    E seleciona o idoso            Maria
    E informa o nome               Dipirona
    E informa a dosagem            500mg
    E informa a data de inicio     2026-05-30
    Quando clicar em Cadastrar
    Entao deve exibir mensagem      cadastrado
    Entao deve redirecionar para lista

CT02 - Cadastro de medicamento sem nome
    E seleciona o idoso            Maria
    E informa a dosagem            500mg
    E informa a data de inicio     2026-05-30
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    nome

CT03 - Cadastro de medicamento sem data de inicio
    E seleciona o idoso            Maria
    E informa o nome               Dipirona
    E informa a dosagem            500mg
    Quando clicar em Cadastrar
    Entao o cadastro nao deve ser concluido
    Entao o campo deve estar invalido    data_inicio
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

Acessar tela de cadastro de medicamento
    Go To    ${URL_NOVO_MEDICAMENTO}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s

E seleciona o idoso
    [Arguments]    ${nome_idoso}
    Select From List By Label    ${SELECT_IDOSO}    ${nome_idoso}

E informa o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa a dosagem
    [Arguments]    ${dosagem}
    Input Text    ${INPUT_DOSAGEM}    ${dosagem}

E informa a data de inicio
    [Arguments]    ${data_iso}
    Execute Javascript
    ...    document.getElementById('data_inicio').value = '${data_iso}';
    ...    document.getElementById('data_inicio').dispatchEvent(new Event('input'));

Entao o campo deve estar invalido
    [Arguments]    ${id_campo}
    ${valido}=    Execute Javascript    return document.getElementById('${id_campo}').checkValidity();
    Should Be Equal    ${valido}    ${False}
```

> **Observação técnica:** o campo de data (`<input type="date">`) é preenchido via JavaScript porque inputs do tipo *date* sempre armazenam o valor em formato ISO (`yyyy-mm-dd`), independentemente do idioma do navegador — isso torna o teste confiável em qualquer locale.
