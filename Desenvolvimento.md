Para começar, clone o repositório na sua máquina e instale as dependências utilizadas por este projeto:

```sh
git clone https://github.com/jean7rafael/selector.git
cd selector
npm install
```
Este projeto utiliza o plano Spark (gratuito) do [Firebase](https://firebase.google.com/) para autenticação de usuários e banco de dados. Do lado do Firebase, criamos dois ambientes para termos mais flexibilidade durante o desenvolvimento. São eles:

- Ambiente de teste: https://banco-de-dados-seletor-times.web.app/
- Ambiente de produção: https://volei-hub.web.app/

Sendo assim, ao desenvolvermos localmente, temos 2 opções:
- 100% local (sem dependência dos serviços remotos do Firebase)
- híbrido (UI local conectada a alguma instância remota do Firebase)

# 1. Desenvolvimento 100% local
Neste modo, emularemos todos os serviços utilizados do Firebase na nossa própria máquina. Esta abordagem tem a vantagem de não utilizarmos nada da nossa quota gratuita, além de nos permitir fazer testes de forma rápida e simples. Mais pra frente, isto deixa super simples rodarmos testes automatizados que de fato usem todos os recursos da aplicação de forma isoladas.

> [!NOTE]
> Como pré requisito, é necessário ter o Emulador do Firebase instalado. Para mais informações sobre como fazer isso, [veja este link](https://firebase.google.com/docs/emulator-suite/install_and_configure#install_the_local_emulator_suite).


Para emular o ambiente do Firebase localmente, basta rodar:
```sh
npm run dev:firebase
```

Isto irá emular apenas os serviços do Firebase que usamos atualmente (Auth, Firestore, Hosting). Além disso, os banco de dados serão populados com amostras para facilitar o desenvolvimento.

Ao fazer modificações na UI, rode o comando abaixo para gerar builds do quasar com source maps incluídos. Isto permitirá que o código fonte permaneça inalterado caso seja necessário debugar no browser. Opcionalmente, é possível gerar builds de produção que serão equivalentes às utilizadas para
```sh
# Gera builds em modo debug
npm run build:debug

# Gera builds de produção
npm run build
```

Os serviços do Firebase localmente em http://127.0.0.1:4000 (ver foto abaixo)
![image](https://github.com/jean7rafael/selector/assets/24776636/909e503c-5b8d-4255-8ce8-c823388d1d57)

A partir daí, é só clicar em qual serviço quer acessar  e boa.



# 2. Desenvolvimento híbrido (UI local + Firebase remoto)
Nesta opção, iremos buildar a UI localmente e configuraremos o projeto para apontar para o ambiente de teste ou produção.
> [!CAUTION]
> Lembre-se que alterações irão afetar diretamente o ambiente conectado. Por este motivo, é preferível utilizar a opção de [desenvolvimento 100% local](https://github.com/jean7rafael/selector/wiki/Desenvolvimento/_edit#1-desenvolvimento-100-local)

Par a UI, basta iniciar o `quasar` com o comando abaixo que irá usufruir de hot-reloading, etc.
```sh
npm run dev
```

Para escolher o ambiente que deseja conectar, crie um arquivo chamado `.env` na raiz do repositório.
Como recomendação, copie o arquivo chamado `.env.example` que terá todas as variáveis de ambiente utilizadas pelo projeto.
```sh
cd selector
cp .env.example .env
```

Edite o arquivo `.env` inserindo as informações de cada variável de ambiente. Elas são obtidas diretamente no Firebase e não serão expostas aqui por motivos de segurança. Procure algum mantenedor do projeto caso entenda que deveria ter acesso a elas
