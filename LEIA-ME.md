# ORÇAFACIL: como colocar na internet

Esta pasta é o site completo. O login usa o **Firebase** (do Google), que envia o e-mail de confirmação do cadastro e o e-mail de recuperação de senha. Os dados de cada conta ficam no seu projeto do Firebase.

## O que tem na pasta

| Arquivo | Para que serve |
|---|---|
| `index.html` | O aplicativo |
| `firebase-config.js` | **O único arquivo que você precisa editar**: aqui entram as chaves do seu Firebase |
| `firestore.rules` | Regras de segurança do banco de dados (você vai colar no Firebase) |
| `firebase.json` | Configuração para publicar com o Firebase Hosting (só se usar essa opção) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.svg` | Ícone e instalação no celular |

Mantenha todos os arquivos juntos, na mesma pasta.

## Passo 1: criar o projeto no Firebase
1. Entre em https://console.firebase.google.com com uma conta Google.
2. Clique em **Adicionar projeto**, dê um nome (por exemplo, `orcafacil`) e conclua. O Google Analytics pode ficar desligado.

## Passo 2: pegar as chaves e colar no `firebase-config.js`
1. Na tela do projeto, clique no ícone **</>** (Web) e dê um apelido ao app.
2. O Firebase mostra um bloco `firebaseConfig = { ... }`. Copie os valores.
3. Abra o arquivo `firebase-config.js` em um editor de texto e troque os valores entre aspas: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId` e `appId`.

A `apiKey` do Firebase não é uma senha. Quem protege os dados são as regras do passo 4.

## Passo 3: ligar o login por e-mail e senha
1. No menu, abra **Authentication** e clique em **Começar**.
2. Na aba **Método de login**, ative **E-mail/senha** (a primeira opção) e salve.
3. Opcional: em **Modelos de e-mail**, escolha o idioma **Português (Brasil)** e ajuste os textos do e-mail de confirmação e do e-mail de redefinição de senha.

## Passo 4: criar o banco de dados e as regras de segurança
1. No menu, abra **Firestore Database** e clique em **Criar banco de dados**.
2. Escolha a região (por exemplo, `southamerica-east1`, em São Paulo) e o **modo de produção**.
3. Abra a aba **Regras**, apague tudo, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

Com essas regras, cada pessoa só enxerga e altera os próprios dados, e só depois de confirmar o e-mail.

## Passo 5: colocar o site no ar (precisa ser um endereço https)

### Opção A: GitHub Pages (dá para fazer só com o celular)
1. Crie uma conta em https://github.com e crie um repositório novo, **público**.
2. Use **Add file > Upload files** e envie **todos os arquivos desta pasta**, um por um se precisar. O arquivo `index.html` tem que ficar na raiz do repositório.
3. Vá em **Settings > Pages**. Em *Source*, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o endereço aparece, no formato `https://seuusuario.github.io/nome-do-repositorio/`.

O código do app fica visível no repositório público, mas os dados dos clientes não: eles ficam no Firebase, protegidos pelas regras.

### Opção B: Netlify (no computador)
1. Acesse https://app.netlify.com/drop.
2. Arraste a pasta inteira (ou o `.zip`) para a página. Você recebe um endereço como `https://nome-aleatorio.netlify.app`.

### Opção C: Firebase Hosting (no computador, usa o terminal)
1. Instale o Node.js (https://nodejs.org) e rode `npm install -g firebase-tools`.
2. Dentro desta pasta, rode `firebase login` e depois `firebase use --add` para escolher o seu projeto.
3. Rode `firebase deploy`. O endereço sai no terminal (`https://seu-projeto.web.app`).

## Passo 6: autorizar o endereço no login
Se você usou a opção A ou B (ou qualquer endereço que não seja do Firebase):
1. No Firebase, abra **Authentication > Configurações > Domínios autorizados**.
2. Clique em **Adicionar domínio** e informe o endereço, sem `https://` (por exemplo, `seuusuario.github.io`).

Sem isso, o login não funciona no seu site.

## Passo 7: primeiro acesso e teste
1. Abra o endereço do site e vá em **Criar conta**.
2. Você recebe um e-mail de confirmação (olhe o spam se não achar). Clique no link e, no app, toque em **Já confirmei**.
3. Faça um teste completo: cadastre um cliente, crie um orçamento, gere um recibo, baixe o PDF e peça a recuperação de senha em **Esqueci minha senha**.
4. No celular, abra o endereço no Chrome e escolha **Adicionar à tela inicial**: o ORÇAFACIL fica com ícone, como um aplicativo.

## Levar os dados da versão do Claude para este site
1. Na versão antiga, aba **Empresa**, toque em **Exportar backup**.
2. No site novo, entre com a sua conta, abra **Empresa** e toque em **Importar**, escolhendo o arquivo salvo.

## Cuidados
- **Cada conta tem os próprios dados.** Não existe equipe dividindo a mesma empresa nesta versão.
- **Backup:** exporte um backup de vez em quando, na aba **Empresa**.
- **LGPD:** o app guarda nome, telefone e endereço de clientes. Avise seus clientes sobre o uso desses dados.
- **Custos:** confira no site do Firebase os limites e preços do plano gratuito, que mudam com o tempo.
- **E-mails:** saem do endereço padrão do Firebase e podem cair no spam no começo.
- **Se aparecer "Firebase ainda não configurado":** o `firebase-config.js` ainda está com os valores de exemplo, ou não foi enviado junto com o `index.html`.
