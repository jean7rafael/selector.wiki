Como esta aplicação utiliza os serviços Firebase Auth, Firebase Firestore and Firebase Hosting, é importante termos um bom setup de desenvolvimento local de modo que não seja necessário utilizá-los a todo momento. Como estamos no plano Spark (gratuito), é razoável utilizarmos apenas para testes mais reais e a utilização normal em produção.

Para emular o ambiente do Firebase localmente, basta rodar:
```sh
npm run dev:firebase
```

Ele irá utilizar o `quasar` para buildar e na sequência rodar os serviços do Firebase localmente em http://127.0.0.1:4000 (ver foto abaixo)
![image](https://github.com/jean7rafael/selector/assets/24776636/909e503c-5b8d-4255-8ce8-c823388d1d57)

Isso nos permite criar/modificar/deletar usuários (Firebase Auth), alterar dados armazenados no banco de dados (Firebase Firestore) e ver isto refletir na nossa aplicação em localhost. Isto sem gastar 1 centavo da nossa quota :D

