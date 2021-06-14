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