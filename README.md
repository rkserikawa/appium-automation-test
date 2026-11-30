# appium-automation-test
Projeto de automação de testes para Appium com Nightwatch com um teste de uso de contextos diferentes APP Nativo para Webview e um teste que verifica formulários CRUD

## Planejamento, execução do projeto

### Framework e Linguagem
Ferramenta de automação escolhida foi Appium para automação mobile de app nativo utilizando a linguagem Javascript, a razão para a utilização destas ferramentas seria a familiaridade para o desenvolvimento dos testes automatizados no menor tempo possível mantendo um padrão com relação ao código das outras automações de teste.

### Automação UI
Para UI a estrutura dos testes foi baseada em POM (Page Object Model), aonde separo por páginas únicas com metodos de testes em ações que o usuário final executa em uma jornada E2E. 
Validações estão sendo executadas com mensagens personalizadas para que qualquer pessoa consiga entender o erro apresentado no relatório de execução de testes além dos códigos apresentados.

### Casos de teste UI
App testado: Wikipedia
Casos de teste caminho feliz: validação de login, pesquisa de artigo. 
Com os casos negativos, cadastro de usuário com nome já utilizado, senha com menos de 8 caracteres, verificação do campo confirmação de senha.

### Problemas de Ambiente UI
O app nativo é de uma versão de produção que pede uma verificação de dois fatores, impedindo testes mais precisos com login para evitar problemas com outros usuários em produção

## Arquitetura de Pastas
```
├───chromedriver-mobile               -- Pasta contendo webdriver para testes em Webview
├───logs                              -- Pasta de logs de execução
├───nightwatch                        -- Pasta do Nightwatch   
│   ├───e2e                           -- Pasta que contem os testes e2e            
│   ├───page-objects                  -- Pasta que contem os métodos de teste e elementos que são chamados pelos testes e2e
│   └───sample-apps                   -- App nativo que está sendo utilizado pelos testes
├───tests_output                      -- Pasta que contém os relatórios de execução
    ├───nightwatch-html-report
```
## Dependencias e Versões
    "@nightwatch/mobile-helper": "^2.0.0",
    "android": "^0.0.8",
    "appium": "^4.0.0",
    "appium-uiautomator2-driver": "^9.3.0",
    "nightwatch": "^3.16.0"

## Instalação
Pré Requisitos
- Possuir Java SDK instalado com variavel de ambiente JAVA_HOME configurado
- Caso já possua outra instalação de uma SDK android, direcionar a instalação para a pasta já utilizada pela variável de ambiente ANDROID_HOME

Passos da instalação:
- Copiar ou clonar projeto para máquina local
- Acessar cmd ou bash disponível para uso
- Acessar a pasta do projeto 
- Executar o comando `npm install`
- Caso seja necessário atualizar o chromedriver-mobile, pegar a versão oficial do chromedriver e substituir o arquivo da pasta /chromedriver-mobile/

## Execução

- Acessar o cmd ou bash de preferência
- Acessar a pasta do projeto
- Executar o comando `npm run login` (testes app nativo de login e formulário)
- Executar o comando `npm run search` (testes webview)
- Os testes serão executados automaticamente
- Relatório será gerado na pasta /tests_output/nightwatch-html-report