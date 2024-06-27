# O problema
Você deseja usar [jest](https://jestjs.io/) para escrever testes que afirmem várias coisas sobre o estado de um DOM. Como parte desse objetivo, você deseja evitar todos os padrões repetitivos que surgem ao fazer isso. Verificando os atributos de um elemento, seu conteúdo de texto, suas classes CSS, você escolhe.

# Esta solução
A biblioteca `@testing-library/jest-dom` fornece um conjunto de correspondentes de customs tokens que você pode usar para estender os matchers. Isso tornará seus testes mais declarativos, fáceis de ler e de manter.

```ts
const element = fixture.nativeElement.querySelector('element');
expect(element).toBeTruthy(); 👎 // sem jest-dom
expect(element).toBeVisible(); 👍 // com jest-dom

const button = fixture.nativeElement.querySelector('button');
expect(button.disabled).toBeTruthy(); 👎 // sem jest-dom
expect(button).toBeDisabled(); 👍 // com jest-dom

const submitButton = fixture.nativeElement.querySelector('button');
expect(submitButton.getAttribute('type')).toBe('submit'); 👎 // sem jest-dom
expect(submitButton).toHaveAttribute('type', 'submit'); 👍 // com jest-dom
```

Segue a documentação do [jest-dom](https://github.com/testing-library/jest-dom) para consultar como testar os componentes e outros tipos.

# Instalação
Este módulo é distribuído via npm que vem junto com o node e deve ser instalado como um dos módulos do seu projeto `devDependencies`:

```
npm install --save-dev @testing-library/jest-dom
```

# Uso
Importe `@testing-library/jest-dom` uma vez (por exemplo, em seu arquivo de configuração de testes) e pronto.
Verifique se dentro do módulo que está trabalhando, existe o import da biblioteca no arquivo `test-setup.ts`. Se não houver, basta incluir:
```
import '@testing-library/jest-dom';
```

### Custom Matchers
Acesse a [documentação oficial](https://github.com/testing-library/jest-dom?tab=readme-ov-file#custom-matchers) para conferir todos os Matchers disponíveis para usar em seus testes.
