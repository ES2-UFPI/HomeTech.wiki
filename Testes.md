# Teste com Jest

<a href="https://jestjs.io/pt-BR/docs/expect"> <img src="https://miro.medium.com/max/1400/1*VxBKV4bcUJ4M7WCuCNmHWw.png" width="300px" height="300px"/> </a>

## Instalação
```
npm i -D ts-jest
npm i -D @types/jest
```

### Exemplo de Teste

```
describe('begin test', () => {
    it('sum test', () => {
        expect(5 + 5).toBe(10)
    })
})
```
<p>configure o script de test no package.json: </p>

```
"test": "jest --no-cache"
```
<p>rode no terminal: </p>

```
npm start
```