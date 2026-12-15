# HouseBill

App Android para controlar gastos da casa entre J e R, com encerramento mensal e cálculo do acerto.

## Gerar o APK pelo GitHub (sem instalar nada)
1. Crie um repositório novo no GitHub e envie todo o conteúdo desta pasta.
   - Pelo site: **Add file > Upload files** e arraste as pastas e arquivos (inclusive a pasta `.github`).
2. Abra a aba **Actions** do repositório. O build "Gerar APK do HouseBill" começa sozinho
   (ou clique em **Run workflow**).
3. Quando terminar (uns 5 min), abra o build e baixe **HouseBill-apk** em *Artifacts*.
4. Descompacte o .zip, copie o `app-debug.apk` para o celular e instale
   (o Android vai pedir para permitir "instalar apps desconhecidos").

## Gerar o APK no seu computador (Android Studio)
```
npm install
npx cap sync android
npx cap open android
```
No Android Studio: **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## Alterar o app
Todo o app está em `www/index.html`. Depois de editar, rode `npx cap sync android` e gere o APK de novo.
Os dados ficam salvos no próprio celular.

## Exportar (PDF, Excel, CSV)
Toque no botão de seta para baixo no topo. Escolha o período atual ou todos os períodos e o formato.
No celular, o arquivo é salvo em Documentos/HouseBill e você pode compartilhar (WhatsApp, e-mail, Drive…).
