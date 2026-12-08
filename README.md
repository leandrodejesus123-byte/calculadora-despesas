# Calculadora de Despesas — APK pelo GitHub

Este projeto gera um APK Android usando GitHub Actions, sem precisar de computador local.

## Como gerar o APK usando apenas o celular

1. Entre em https://github.com e crie uma conta gratuita ou entre na sua conta.
2. Toque no **+** e escolha **New repository**.
3. Dê o nome `calculadora-despesas`, marque **Public** (ou Private, se preferir) e crie o repositório.
4. No repositório, use **Add file > Upload files** e envie todo o conteúdo desta pasta ZIP, incluindo a pasta oculta `.github` e o arquivo `build-apk.yml` dentro dela.
   - Se o aplicativo do GitHub não mostrar a opção de enviar pastas, abra github.com no Chrome e ative **Versão para computador**.
   - Confirme que o caminho no GitHub ficou `.github/workflows/build-apk.yml`.
5. Faça **Commit changes**.
6. Abra a aba **Actions** do repositório e toque na execução chamada **Gerar APK Android**.
7. Aguarde ficar verde como **Success**.
8. Abra a execução concluída e, em **Artifacts**, toque em `Calculadora-de-Despesas-APK` para baixar o ZIP que contém `app-debug.apk`.
9. Extraia esse ZIP no celular e toque em `app-debug.apk` para instalar. O Android pode pedir autorização para instalar apps dessa fonte.

## Sobre o aplicativo

- Não solicita permissão de internet.
- A calculadora abre a página HTML empacotada no próprio aplicativo.
- Os dados são salvos localmente no aparelho pelo armazenamento do WebView.
- Desinstalar o app ou limpar seus dados pode apagar os lançamentos.
- O APK de depuração é adequado para instalação pessoal e testes.

## Estrutura esperada no GitHub

A pasta `.github/workflows/build-apk.yml` precisa ser enviada junto com `app`, `build.gradle`, `settings.gradle` e os demais arquivos do projeto.
