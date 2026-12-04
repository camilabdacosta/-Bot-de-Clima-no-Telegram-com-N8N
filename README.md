# Chatbot Telegram de Temperatura

Chatbot desenvolvido no n8n que recebe o nome de uma cidade brasileira pelo Telegram, consulta a temperatura atual na API gratuita da OpenWeather e envia uma resposta curta em português.

## Arquivos da entrega

A entrega obrigatória é composta por:

- `workflow-chatbot-telegram.json`: workflow exportado do n8n.

- `README.md`: instruções de importação, configuração e execução.

Não é utilizado Docker neste projeto, portanto o arquivo `docker-compose.yml` não faz parte da entrega.

## Requisitos atendidos

O workflow contém:

- **Telegram Trigger** para receber mensagens de texto;

- variável `queue` com o texto recebido pelo usuário;

- normalização de espaços, acentos e letras minúsculas;

- consulta ao endpoint `https://api.openweathermap.org/data/2.5/weather`;

- parâmetro `q` preenchido com a variável `queue`;

- parâmetros `units=metric` e `lang=pt_br`;

- chave da OpenWeather obtida por `{{$env.OPENWEATHER_API_KEY}}`;

- validação do código de resposta e da temperatura retornada;

- caminho de sucesso e caminho de erro;

- envio da resposta pelo nó **Telegram Send Message**;

- nenhuma credencial real gravada no arquivo JSON.

> A OpenWeather chama o parâmetro de consulta de `q`. O workflow mantém a entrada do usuário na variável interna `queue` e envia seu valor no parâmetro `q` da API.

## Variáveis esperadas

Configure estas variáveis no ambiente em que o n8n é executado:

```
OPENWEATHER_API_KEY=sua_chave_da_openweather
TELEGRAM_BOT_TOKEN=seu_token_do_botfather
```

Nunca publique os valores reais dessas variáveis no GitHub, no README ou no arquivo JSON.

## Como criar o bot do Telegram

1. Abra o Telegram e procure por `@BotFather`.

1. Envie o comando `/newbot`.

1. Informe o nome e o username do bot. O username deve terminar com `bot`.

1. O BotFather fornecerá o valor de `TELEGRAM_BOT_TOKEN`.

1. Guarde esse token em local seguro.

## Como obter a chave da OpenWeather

1. Crie uma conta em [https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up).

1. Confirme o cadastro, se necessário.

1. Acesse [https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys).

1. Copie uma API Key existente ou crie uma nova.

1. Configure o valor como `OPENWEATHER_API_KEY` no ambiente do n8n.

Exemplo em um terminal Linux:

```bash
export OPENWEATHER_API_KEY="sua_chave_da_openweather"
export TELEGRAM_BOT_TOKEN="seu_token_do_telegram"
```

Se o n8n for iniciado como serviço, container ou processo gerenciado, configure essas variáveis no ambiente desse serviço e reinicie o n8n depois da alteração.

## Como importar o workflow no n8n

1. Abra a interface do n8n.

1. Selecione **Workflows** e crie um workflow novo.

1. Abra o menu de opções do workflow.

1. Escolha **Import from File**.

1. Selecione o arquivo `workflow-chatbot-telegram.json`.

1. Salve o workflow.

## Como configurar a credencial do Telegram no n8n

O Telegram usa uma credencial própria do n8n. O token não fica dentro do JSON exportado.

1. Abra o nó **Telegram Trigger**.

1. No campo **Credential to connect with**, escolha **Create New Credential** ou selecione uma credencial existente do tipo **Telegram API**.

1. No campo **Access Token**, informe o valor de `TELEGRAM_BOT_TOKEN` obtido com o BotFather.

1. Salve a credencial.

1. Abra o nó **Telegram - Enviar temperatura** e selecione a mesma credencial.

1. Abra o nó **Telegram - Enviar erro** e selecione a mesma credencial.

1. Salve o workflow.

## Como configurar a OpenWeather no n8n

O nó **Consultar OpenWeather** já está configurado para usar:

- URL: `https://api.openweathermap.org/data/2.5/weather`;

- `q`: valor normalizado da variável `queue`;

- `units`: `metric`;

- `lang`: `pt_br`;

- `appid`: `{{$env.OPENWEATHER_API_KEY}}`.

Não substitua a expressão do campo `appid` pela chave literal. Verifique se `OPENWEATHER_API_KEY` está disponível no processo do n8n e reinicie o n8n se a variável tiver sido adicionada depois que ele foi iniciado.

## Como executar o chatbot

1. Ative o workflow no n8n usando o botão **Active**.

1. Abra o bot no Telegram.

1. Envie uma cidade no formato recomendado:

```
Belo Horizonte,MG,BR
```

1. O bot deverá responder com uma mensagem semelhante a:

```
🌤️ A temperatura em Belo Horizonte é de 25°C.
```

A temperatura exata depende do momento da consulta.

Também são aceitas entradas como:

```
São Paulo,SP
Curitiba,PR,BR
Rio de Janeiro, RJ, BR
```

## Tratamento de erros

Quando a cidade não for encontrada, a API retornar erro ou a resposta não tiver os campos esperados, o fluxo seguirá pelo caminho de erro e enviará:

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```
