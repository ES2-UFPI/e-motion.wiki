### Introdução 

O objetivo deste tutorial é mostrar como executar testes unitários com Jest e TypeScript de forma objetiva e clara.


### Instalação
Primeiramente você instala o TypeScript:
```
yarn add typescript -D
```

Agora você pode instalar o Jest:
```
yarn add jest -D
```

Por fim você precisa instalar o pacote ts-jest e outro pacote com os tipos do Jest:
```
yarn add ts-jest @types/jest -D
```

### Configuração
Antes de iniciar os testes você precisar configurar o preset. No Jest o preset é um conjunto de configurações que servem de base.
Embora essas configurações sejam muito simples, o ts-jest disponibiliza um comando para criar o arquivo jest.config.js com o preset correto.
```
npx ts-jest config:init
```

Para mais detalhes sobre as configurações do Jest veja estes links:

- [Configurações jest](https://jestjs.io/docs/configuration)

### Executando Testes com Jest e TypeScript
Por padrão o Jest executa todos os arquivos que ficam na pasta __tests__ ou que tenham os trechos "test" ou "spec" no nome do arquivo.

Digamos que você tenha o arquivo "/src/index.ts", para testar suas funções basta você criar o arquivo "__tests__/index.test.ts".

```.ts
"/src/index.ts"

export function double(x: number): number {
  return x * 2;
}

export function sum(x: number,y: number): number {
  return x + y;
}
```

```.ts
"__tests__/index.test.ts"

import { double, sum} from '../src/index';

describe('testing index file', () => {

  test('double function', () => {
    expect(double(5)).toBe(10);
  });

 test('sum function', () => {
    expect(sum(5,5)).toBe(10);
  });
  
});
```

Neste exemplo contém um grupo de testes definido pela função describe e dentro do grupo tem dois testes definidos com a função test. Lembrando que também é possível criar sub-grupos com a função describe.

Dentro da função test você precisa declarar uma expectativa seguida de um "matcher". Neste exemplo, expect é a expectativa e toBe é o matcher. Ou seja, você espera que o retorno de uma função (ou uma varíavel) seja igual a um determinado valor. O matcher mais comum é o toBe e que funciona muito bem para comparar valores primitivos, porém com o tempo você precisará de matchers mais avançados. Eu fiz uma lista com os matchers mais populares:

- toEqual: Útil para verificar objetos e suas propriedades
- toBeFalsy: Útil para verificar valores que podem ser convertidos para false por meio da coerção do JavaScript.
- toBeTruthy: Útil para verificar valores que podem ser convertidos para true por meio da coerção do JavaScript.
- toContain: Útil para verificar arrays com valores primitivos.
- toContainEqual: Útil para verificar arrays com objetos.
- toMatch: Útil para verificar strings e expressões regulares.
- toThrow: Útil para verificar se uma função lançou uma exceção.
- Obs: Algo muito interessante sobre os matchers, é que se você usar o prefixo .not a condição será invertida. Por exemplo: ```expect(1).not.toBe(2);```

Para realizar os testes, execute este comando:
```
npx jest
```
Pronto! Agora se algum teste falhar o Jest vai mostrar uma mensagem de erro. Como estamos utilizando Jest e TypeScript, vale destacar que inconsistências de tipos também serão apresentadas.

### Testes Assíncronos com Promises
Como vamos testar nossa API, algo muito comum é testar funções assícronas. Por exemplo, digamos que você tenha a seguinte função:

```.ts
"./src/promises"

export function waitSeconds(seconds: number): Promise<string> {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(`waited ${seconds} seconds`);
    }, seconds * 1000);
  });
}

```
Basicamente essa é uma função que aguarda alguns segundos e retorna uma mensagem. Ela tem como parâmetro um número que represente a quantidade de segundos e retorna uma Promise<string>.

Você pode testar isso de várias maneiras, mas eu separei quatro tipos de testes para esta função:

```.ts
"__tests__/promises.test.ts"

import { waitSeconds } from '../src/promises';

describe('Example of asynchronous testing', () => {
  test('testing with async/await', async () => {
    expect(await waitSeconds(1)).toBe('waited 1 seconds');
  });

  test('testing returning a promise', () => {
    return expect(waitSeconds(1.5)).resolves.toBe('waited 1.5 seconds');
  });

  test('testing returning a promise with callback function', () => {
    return waitSeconds(0.5).then((response) => {
      expect(response).toBe('waited 0.5 seconds');
    });
  });

  test('testing with callback function', (done) => {
    waitSeconds(0.8).then((response) => {
      expect(response).toBe('waited 0.8 seconds');
      done();
    });
  });
});
```
Vale destacar que embora sejam quatro tipos diferentes de testes, o resultado deles é o mesmo e você pode escolher o que for mais conveniente para seu caso. 

Sendo um pouco mais especifico para testar um requisição de fato.

Vamos implementar um módulo simples que busca dados de usuário de uma API e retorna o nome de usuário.

```.ts
// user.js
import request from './request';

export function getUserName(userID) {
  return request('/users/' + userID).then(user => user.name);
}

```
Na implementação acima, esperamos que o módulo request.js retorne uma promessa. Encadeiamos uma chamada para então para receber o nome do usuário

Agora imagine uma implementação de request.js que vai para a rede e busca alguns dados do usuário:

// request.js
const http = require('http');

export default function request(url) {
  return new Promise(resolve => {
    // Isto é um exemplo de uma requisição http, por exemplo para buscar
    // dados de usuário de uma API.
    // Este modulo está sendo simulado em __mocks__/request.js
    http.get({path: url}, response => {
      let data = '';
      response.on('data', _data => (data += _data));
      response.on('end', () => resolve(data));
    });
  });
}

```
Como não queremos acessar a rede em nosso teste, criaremos uma simulação manual para nosso módulo request.js na pasta __mocks__ (a pasta diferencia maiúsculas de minúsculas, __MOCKS__ não funcionará). Pode ficar parecido com:

```.ts
// __tests__/user-test.js
jest.mock('../request');

import * as user from '../user';

// A afirmação para uma promessa deve ser retornada.
it('funciona com promessas', () => {
  expect.assertions(1);
  return user.getUserName(4).then(data => expect(data).toEqual('Mark'));
});  
```
Agora vamos escrever um teste para a nossa funcionalidade async.
```.ts
// __mocks__/request.js
const users = {
  4: {name: 'Mark'},
  5: {name: 'Paul'},
};

export default function request(url) {
  return new Promise((resolve, reject) => {
    const userID = parseInt(url.substr('/users/'.length), 10);
    process.nextTick(() =>
      users[userID]
        ? resolve(users[userID])
        : reject({
            error:
it('funciona com promessas', () => {
  expect.assertions(1);
  return user.getUserName(4).then(data => expect(data).toEqual('Mark'));
});
```
Nós chamamos jest.mock('../request') para informar Jest para usar nossa simulação manual. it espera que o valor de retorno seja uma promessa que vai ser resolvida. Você pode encadear quantas Promises quiser e ligar para esperar a qualquer momento, desde que devolva uma Promises no final.

Utilizando a abordagem async/await apresentada mais acima

```.ts
// async/await pode ser usado.
it('funciona com async/await', async () => {
  expect.assertions(1);
  const data = await user.getUserName(4);
  expect(data).toEqual('Mark');
});

// async/await também pode ser usado com `.resolves`.
it('funciona com async/await e resolves', async () => {
  expect.assertions(1);
  await expect(user.getUserName(5)).resolves.toEqual('Paul');
});
```