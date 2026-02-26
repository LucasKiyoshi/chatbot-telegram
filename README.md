# 🌤️ Telegram Weather Chatbot - n8n Workflow

Este projeto consiste em um fluxo automatizado construído no n8n que atua como um chatbot no Telegram. O usuário envia o nome de uma cidade e o bot responde com a temperatura atual, arredondada e formatada de forma amigável.

## 🚀 Funcionalidades

- Gatilho via mensagem de texto no Telegram.
- Tratamento e higienização de dados de entrada.
- Integração com a API da OpenWeatherMap.
- Tratamento de erros onde retorna mensagem amigável caso a cidade não seja encontrada.
- **Integração com Google Gemini:** Reescreve a mensagem de forma natural.
- **Sistema de Fallback:** Caso a cota da IA acabe ou a chave falhe, o bot continua operando deterministicamente via Code Node.

## 🛠️ Pré-requisitos

Para rodar este fluxo, você precisará de:

1. Uma instância do [n8n](https://n8n.io/) rodando.
2. Um Token de Bot do Telegram (gerado via BotFather).
3. Uma API Key da OpenWeatherMap.
4. (Opcional) Uma API Key do Google Gemini.

## 🔑 Configuração das Credenciais (Variáveis Esperadas)

Este fluxo foi construído priorizando a segurança e não contém chaves embutidas. Após importar, você deve configurar as seguintes credenciais no seu n8n:

1. **Telegram:** Abra o nó `Telegram Trigger` e crie/selecione uma credencial do tipo _Telegram API_ contendo o seu `TELEGRAM_BOT_TOKEN`.
2. **OpenWeather:** Dependendo da sua configuração, insira sua chave da OpenWeatherMap criando uma variável de ambiente chamada `OPENWEATHER_API_KEY` ou configurando a credencial nativa do nó HTTP Request.

## 🤖 Como ativar o Google Gemini (Funcionalidade Opcional)

O nó do Google Gemini já está posicionado no caminho de "Sucesso" do fluxo, logo após a extração dos dados de temperatura.
Para ativá-lo:

1. Abra o nó `Google Gemini`.
2. Crie uma nova credencial inserindo a sua Google AI API Key.
3. Certifique-se de manter o nó ativado.
   > **Nota de Avaliação:** Se nenhuma credencial do Gemini for fornecida, o workflow usará automaticamente o nó de Fallback (Code Node) para garantir que o bot envie a resposta padrão determinística sem custos.

## 🐳 Infraestrutura e Hospedagem (Docker Compose)

Todo o ambiente deste projeto foi provisionado e configurado do zero por mim. A infraestrutura está hospedada em uma **VPS da Hostinger**, utilizando o **Portainer** para o gerenciamento visual dos contêineres Docker:

1. Para fins de documentação e reprodutibilidade, disponibilizei neste repositório um arquivo `docker-compose.yml` base. Ele reflete a arquitetura real utilizada em produção (contemplando o n8n e o Nginx Proxy Manager para o proxy reverso e SSL).

> **Aviso de Segurança:** O arquivo foi higienizado. Todas as informações sensíveis e credenciais reais (como domínios, usuários e senhas do banco de dados) foram substituídas por _placeholders_ genéricos (ex: `meu_usuario`, `minha_senha`) para manter as boas práticas de segurança.
