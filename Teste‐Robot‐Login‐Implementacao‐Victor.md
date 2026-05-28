# Implementação do Teste — Robot Framework + SeleniumLibrary

## Tela testada

Tela de Login — `http://localhost:5000/auth/login`

## Ferramenta

- Robot Framework 7.4.2
- SeleniumLibrary
- Navegador: Firefox

## Arquivo de teste

O script completo está disponível no repositório:

[tests/robot/login.robot](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/login.robot)

## Comando de execução

```bash
robot --outputdir tests/robot/results tests/robot/login.robot
```

## Estrutura do teste

### Settings

```robot
*** Settings ***
Library    SeleniumLibrary
Library    /home/victor/HelpAge/tests/robot/firefox_options.py

Suite Setup       Abrir navegador
Suite Teardown    Fechar navegador
Test Setup        Acessar tela de login
```

### Casos de Teste

```robot
*** Test Cases ***
CT01 - Login com credenciais válidas
    E informa o email    maria@helpage.com
    E informa a senha    123456
    Quando clicar em Entrar
    Então deve ser redirecionado para o dashboard

CT02 - Login com email nao cadastrado
    E informa o email    naoexiste@helpage.com
    E informa a senha    123456
    Quando clicar em Entrar
    Então deve exibir mensagem de erro    E-mail ou senha incorretos.

CT03 - Login com senha incorreta
    E informa o email    maria@helpage.com
    E informa a senha    senhaerrada
    Quando clicar em Entrar
    Então deve exibir mensagem de erro    E-mail ou senha incorretos.
```

### Keywords

```robot
*** Keywords ***
Abrir navegador
    ${options}=    Get Firefox Options
    Create Webdriver    Firefox    options=${options}
    Maximize Browser Window

Acessar tela de login
    Go To    ${URL_LOGOUT}
    Go To    ${URL}
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s

E informa o email
    [Arguments]    ${email}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando clicar em Entrar
    Click Button    ${BOTAO_ENTRAR}

Então deve ser redirecionado para o dashboard
    Wait Until Location Contains    /    timeout=5s
    Page Should Contain    Olá

Então deve exibir mensagem de erro
    [Arguments]    ${mensagem}
    Wait Until Page Contains    ${mensagem}    timeout=5s
```