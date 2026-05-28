# Implementação do Teste — Robot Framework + SeleniumLibrary

## Tela testada

Tela de Cadastro — `http://localhost:5000/auth/cadastro`

## Ferramenta

- Robot Framework 7.4.2
- SeleniumLibrary
- Navegador: Firefox

## Arquivo de teste

O script completo está disponível no repositório:

[tests/robot/cadastro.robot](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/cadastro.robot)

## Comando de execução

```bash
robot --outputdir tests/robot/results tests/robot/cadastro.robot
```

## Estrutura do teste

### Settings

```robot
*** Settings ***
Library    SeleniumLibrary
Library    /home/victor/HelpAge/tests/robot/firefox_options.py

Suite Setup       Abrir navegador
Suite Teardown    Fechar navegador
Test Setup        Acessar tela de cadastro
```

### Casos de Teste

```robot
*** Test Cases ***
CT01 - Cadastro com dados validos
    E informa o nome     Pedro Teste
    E informa o email    pedro@teste.com
    E informa a senha    123456
    E confirma a senha   123456
    Quando clicar em Cadastrar
    Então deve exibir mensagem de sucesso    Cadastro realizado! Faça login.

CT02 - Cadastro com senhas diferentes
    E informa o nome     Pedro Teste
    E informa o email    pedro2@teste.com
    E informa a senha    123456
    E confirma a senha   654321
    Quando clicar em Cadastrar
    Então deve exibir mensagem de erro    As senhas não coincidem.

CT03 - Cadastro com email ja cadastrado
    E informa o nome     Pedro Teste
    E informa o email    maria@helpage.com
    E informa a senha    123456
    E confirma a senha   123456
    Quando clicar em Cadastrar
    Então deve exibir mensagem de erro    Este e-mail já está cadastrado.
```

### Keywords

```robot
*** Keywords ***
Abrir navegador
    ${options}=    Get Firefox Options
    Create Webdriver    Firefox    options=${options}
    Maximize Browser Window

Acessar tela de cadastro
    Go To    ${URL_LOGOUT}
    Go To    ${URL}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s

E informa o nome
    [Arguments]    ${nome}
    Input Text    ${INPUT_NOME}    ${nome}

E informa o email
    [Arguments]    ${email}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}
    Input Password    ${INPUT_SENHA}    ${senha}

E confirma a senha
    [Arguments]    ${confirma}
    Input Password    ${INPUT_CONFIRMA}    ${confirma}

Quando clicar em Cadastrar
    Click Button    ${BOTAO_CADASTRAR}

Então deve exibir mensagem de sucesso
    [Arguments]    ${mensagem}
    Wait Until Page Contains    ${mensagem}    timeout=5s

Então deve exibir mensagem de erro
    [Arguments]    ${mensagem}
    Wait Until Page Contains    ${mensagem}    timeout=5s
```