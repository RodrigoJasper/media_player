# Média Player

Player de música que toca os arquivos de uma pasta do seu Google Drive. Roda como PWA (instala no celular) e fica hospedado de graça no GitHub Pages.

## Arquivos do projeto

- `index.html`: o app inteiro.
- `config.js`: onde você cola o Client ID do Google (único arquivo que você edita).
- `manifest.webmanifest`, `sw.js` e os ícones `.png`: fazem o app instalar no celular.

## 1. Criar o acesso ao Google Drive (Google Cloud)

Faça isso uma vez, pelo navegador, em https://console.cloud.google.com

1. Crie um projeto novo (nome livre, por exemplo "Media Player").
2. Menu **APIs e serviços > Biblioteca**. Procure **Google Drive API** e clique em **Ativar**.
3. Menu **APIs e serviços > Tela de permissão OAuth** (ou "Google Auth Platform").
   - Tipo de usuário: **Externo**.
   - Preencha nome do app e seu e-mail.
   - Em **Escopos**, adicione `.../auth/drive.readonly`.
   - Em **Usuários de teste**, adicione **o seu e-mail do Google**. Sem isso o login é bloqueado.
   - Deixe o app em modo **Teste**. Não precisa publicar.
4. Menu **APIs e serviços > Credenciais > Criar credenciais > ID do cliente OAuth**.
   - Tipo: **Aplicativo da Web**.
   - Em **Origens JavaScript autorizadas**, coloque o endereço do seu GitHub Pages **sem barra no final e sem o nome do repositório**: `https://SEUUSUARIO.github.io`
   - Deixe "URIs de redirecionamento" vazio.
5. Copie o **ID do cliente** (termina com `.apps.googleusercontent.com`).
6. Abra o `config.js` e troque `COLE_AQUI_SEU_CLIENT_ID.apps.googleusercontent.com` pelo seu ID. O Client ID não é segredo, pode ficar no repositório.

## 2. Publicar no GitHub Pages

1. Em github.com, crie um repositório **público** (por exemplo `media-player`).
2. Envie **todos os arquivos** deste projeto para a raiz do repositório (botão **Add file > Upload files**).
3. Vá em **Settings > Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`. Salve.
4. Em alguns minutos o app abre em `https://SEUUSUARIO.github.io/media-player/`.

O repositório público não expõe suas músicas: elas continuam no seu Drive e só abrem depois do login com a sua conta.

## 3. Organizar as músicas no Drive

Use esta estrutura:

```
Minhas músicas/            <- pasta principal (esta é a que você cola no app)
  Lia Monteiro/            <- pasta do artista
    Estrada de terra/      <- pasta do álbum
      cover.jpg            <- capa do álbum (opcional)
      01 - Estrada de terra.mp3
      02 - Poeira dourada.mp3
  Caio Barreto/
    Madrugada/
      ...
```

- Formatos: mp3, m4a, aac, ogg, opus, wav e flac (depende do aparelho tocar o formato).
- A ordem das faixas segue o nome do arquivo. O número no começo ("01 - ") some do título.
- A capa pode ser qualquer imagem na pasta do álbum. Nomes como `cover`, `folder` ou `capa` têm prioridade. Imagens acima de 4 MB são ignoradas.
- Músicas direto na pasta do artista (sem álbum) entram no álbum "Avulsas".

## 4. Usar o app

1. Abra o endereço do GitHub Pages no celular.
2. Toque em **Entrar com o Google**. Na primeira vez aparece "O Google não verificou este app". Isso é normal, porque o app é só seu. Toque em **Avançado** e depois em **Acessar Média Player**.
3. Abra **Configurações** (engrenagem no menu lateral), cole o link da pasta principal do Drive e toque em **Salvar e ler**.
4. Pronto: a biblioteca aparece, e fica guardada no aparelho. Para pegar músicas novas, use **Atualizar biblioteca**.

## 5. Instalar no celular

- **Android (Chrome):** menu de três pontos > **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** botão Compartilhar > **Adicionar à Tela de Início**.

## Bom saber

- **O login dura 1 hora.** É um limite do Google para apps sem servidor. Depois disso, toque em **Entrar** (aparece um aviso amarelo na tela inicial) e volte a tocar. A biblioteca continua visível sem login, só tocar música exige.
- **Sem internet não toca.** O app abre offline, mas as músicas vêm do Drive.
- **Segundo plano:** no Android costuma funcionar bem, com controles na tela de bloqueio. No iPhone o áudio pode pausar ao bloquear a tela, então teste no seu aparelho.
- **Quando mudar o app:** se atualizar os arquivos no GitHub e o celular continuar mostrando a versão antiga, feche e abra o app duas vezes.

## Problemas comuns

- **"Erro 400: origin_mismatch"**: a origem cadastrada no passo 1.4 está diferente do endereço real. Confira se é `https://SEUUSUARIO.github.io`, sem `/media-player` no final.
- **"Acesso bloqueado: app não concluiu a verificação"**: seu e-mail não está em **Usuários de teste** (passo 1.3).
- **"Não consegui ler a pasta"**: confira se o link é de uma pasta (não de um arquivo) e se a conta logada tem acesso a ela.
- **Uma faixa não toca**: o formato pode não ser aceito pelo aparelho (flac em alguns Androids, por exemplo). Converta para mp3 ou m4a.
