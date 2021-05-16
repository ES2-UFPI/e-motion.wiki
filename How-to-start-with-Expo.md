# Introdução

Seja muito bem vindo ao tutorial de como começar um projeto com Expo!

O vídeo referente a este tutorial está disponível neste **[link](https://youtu.be/PjTulYCxfDQ)**.

Expo é uma estrutura e uma plataforma para aplicações React universais. É um conjunto de ferramentas e serviços criados em torno de plataformas React Native e nativas que ajudam a desenvolver, construir, implantar e iterar rapidamente em aplicativos iOS, Android e web a partir da mesma base de código JavaScript / TypeScript.

Para começar, vamos configurar nosso ambiente de desenvolvimento com algumas ferramentas fundamentais para nossa aplicação front-end.

# Preparando o ambiente

Existem duas ferramentas que você precisa para desenvolver aplicativos com Expo: um aplicativo de linha de comando chamado Expo CLI, utilizado para inicializar e servir seu projeto, e um aplicativo chamado Expo Go, para visualizar e interagir com seu aplicativo no iOS e Android.

## Instalando Expo CLI

No terminal da sua máquina, execute o comando a seguir:

```bash
npm install --global expo-cli
```

Caso não tenha familiaridade com a ferramenta NPM, consulte o tutorial sobre Node.js **[aqui](https://github.com/ES2-UFPI/e-motion/wiki/How-to-start-with-Node.JS)**.

## Aplicativo Expo Go para iOS e Android

O Expo Go permite que você abra aplicativos que estão sendo servidos por meio da Expo CLI. A seguir se encontram os links de acesso para fazer download do Expo Go:

**[Link do Expo Go na Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)**

**[Link do Expo Go na App Store](https://itunes.com/apps/exponent)**

Uma vez que o Expo CLI e o Expo Go forem instalados, podemos criar nosso primeiro aplicativo.

# Criando nosso primeiro aplicativo

Neste ponto, devemos ter o Expo CLI instalado em nossa máquina de desenvolvimento e o aplicativo Expo Go em um dispositivo ou emulador físico iOS ou Android.

## Projeto Inicial

### Iniciando o projeto

No terminal da sua máquina, execute o comando a seguir:

```bash
expo init meu-projeto
```

Após a execução do comando, será preciso selecionar um template. Escolha a opção “blank (typescript)”.

Acesse o diretório da sua aplicação utilizando o comando a seguir:

```bash
cd meu-projeto
```

Para iniciar seu aplicativo, utilize o comando a seguir:

```bash
expo start
```

Quando você executa o expo start (ou npm start), o Expo CLI inicia o Metro Bundler, que é um servidor HTTP que compila o código JavaScript de nosso aplicativo usando Babel e o serve ao aplicativo Expo. Ele também exibe Expo Dev Tools, uma interface gráfica para Expo CLI.

### Abrindo o aplicativo no smartphone

No seu iPhone ou iPad, abra o aplicativo "Câmera" padrão da Apple e escaneie o código QR que você vê no terminal ou no Expo Dev Tools.

No seu dispositivo Android, pressione "Scan QR Code" na guia "Projects" do aplicativo Expo Go e digitalize o código QR que você vê no terminal ou no Expo Dev Tools.

Pronto! Agora qualquer mudança feita no código do seu aplicativo poderá ser visualizada quase em tempo real no seu dispositivo.

## Desenvolvendo o Projeto

Agora, vamos desenvolver um aplicativo mais funcional. Serão desenvolvidas duas telas: uma de login e outra de perfil de um usuário. Antes de iniciar o desenvolvimento, será preciso fazer a configuração de ambiente para uso da biblioteca React Navigation, necessária para a navegação entre as páginas de login e perfil.

### Configuração de Ambiente para uso da React Navigation

Instale o pacote react-navigation com o comando a seguir, via terminal:

```bash
npm install @react-navigation/native
```

Instale as dependências:

```bash
npm install react-native-reanimated react-native-gesture-handler react-native-screens  @react-native-community/masked-view @react-navigation/stack
```

Instale a dependência react-native-safe-area-context:

```bash
expo install react-native-safe-area-context
```

Pronto! Agora o ambiente está pronto para o desenvolvimento da aplicação. Um vídeo com a configuração do ambiente e o desenvolvimento da aplicação pode ser acessado no início da página.
