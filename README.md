<p align="center">
  <img src="S.P.A-TCC/assets/logo.png" alt="Logo do S.P.A." width="160">
</p>

<h1 align="center">S.P.A. — Segurança Pessoal Ativa</h1>

<p align="center">
  Aplicativo mobile de segurança pessoal desenvolvido como Trabalho de Conclusão de Curso (TCC)<br>
  do curso <b>Técnico em Desenvolvimento de Sistemas</b> — ETEC Profª Ilza Nascimento Pintus (2023)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-0.71-61DAFB?logo=react&logoColor=white" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-SDK_48-000020?logo=expo&logoColor=white" alt="Expo SDK 48">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PHP-backend-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/status-concluído-brightgreen" alt="Status: concluído">
</p>

---

## Sobre o projeto

O **S.P.A.** é um aplicativo feito para ajudar o usuário a pedir ajuda rapidamente em situações de risco. Ele reúne em um só lugar os telefones de emergência, a localização atual do usuário, os contatos de confiança e informações úteis sobre serviços públicos de segurança e saúde.

## Funcionalidades

| Tela | O que faz |
| --- | --- |
| **Boas-vindas e instruções** | Apresenta o app e explica como cadastrar os locais que você frequenta (trabalho, escola, casa). |
| **Login e cadastro** | Criação de conta e acesso, com os dados salvos no servidor e a sessão guardada no aparelho (AsyncStorage). |
| **Início (mapa)** | Mostra a sua localização atual no mapa e permite marcar pontos e enviar SMS para um contato. |
| **Contatos** | Lista os contatos do celular, com busca, para escolher as pessoas de confiança. |
| **Serviços** | Ligação com um toque para Polícia (190), SAMU (192), Bombeiros (193) e CVV (188). |
| **Notícias** | Atalhos para os sites do Corpo de Bombeiros, Polícia Civil, SAMU, CVV e Conecte SUS. |
| **Informativa** | Passo a passo para ativar o SOS de emergência nas configurações do próprio celular. |
| **Código / QR Code** | Gera um código de identificação do usuário, exibido em QR Code e com opção de copiar. |
| **Chat** | Atalhos de mensagem para contatos da família. |
| **Perfil** | Exibe os dados da conta e permite excluí-la. |

## Tecnologias

- **[React Native](https://reactnative.dev/) 0.71** com **[Expo](https://expo.dev/) SDK 48**
- **React Navigation 6** (stack e bottom tabs)
- **react-native-maps** e **expo-location** (mapa e geolocalização)
- **expo-contacts** (acesso aos contatos)
- **react-qr-code** e **expo-clipboard** (QR Code e copiar código)
- **AsyncStorage** (sessão do usuário)
- **PHP + MySQL** no backend (login, cadastro e perfil)

## Estrutura

```
S.P.A-TCC/
├── App.js               # Ponto de entrada (NavigationContainer)
├── navigation/
│   ├── StackNavigation.js  # Fluxo: boas-vindas → login/cadastro → app
│   └── BottomTab.js        # Abas: Início, Contatos, Serviços, Notícias, Perfil
├── components/          # Telas do aplicativo
└── assets/              # Ícones, logo e imagens
```

## Como rodar

Pré-requisitos: **Node.js 22 ou superior** e o app **Expo Go** no celular (compatível com o SDK 48) ou um emulador Android/iOS.

```bash
git clone https://github.com/TiagoBernardoSantos/Tcc.git
cd Tcc/S.P.A-TCC
npm install
npm start
```

Depois, leia o QR Code exibido no terminal com o Expo Go.

> **Observação:** o backend em PHP ficava hospedado no 000webhost, serviço que foi encerrado. Por isso, **login, cadastro e perfil não funcionam mais**. As demais telas (mapa, contatos, serviços de emergência, notícias e QR Code) continuam funcionando normalmente.

## Autor

**Tiago Bernardo Santos** — [GitHub](https://github.com/TiagoBernardoSantos)

Projeto desenvolvido como TCC do curso Técnico em Desenvolvimento de Sistemas da ETEC Profª Ilza Nascimento Pintus, em São José dos Campos - SP.
