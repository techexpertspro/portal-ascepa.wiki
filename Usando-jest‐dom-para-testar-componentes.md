# O problema
Você deseja usar [jest](https://jestjs.io/) para escrever testes que afirmem várias coisas sobre o estado de um DOM. Como parte desse objetivo, você deseja evitar todos os padrões repetitivos que surgem ao fazer isso. Verificando os atributos de um elemento, seu conteúdo de texto, suas classes CSS, você escolhe.

# Esta solução
A biblioteca `@testing-library/jest-dom` fornece um conjunto de correspondentes de brincadeira personalizados que você pode usar para estender a brincadeira. Isso tornará seus testes mais declarativos, fáceis de ler e de manter.

Segue a documentação do [jest-dom](https://github.com/testing-library/jest-dom) para consultar como testar os componentes e outros tipos.

# Instalação
Este módulo é distribuído via npm que vem junto com o node e deve ser instalado como um dos módulos do seu projeto `devDependencies`:

`npm install --save-dev @testing-library/jest-dom`

# Uso
Importe `@testing-library/jest-dom` uma vez (por exemplo, em seu arquivo de configuração de testes) e pronto:

## toBeInvalid

`toBeInvalid()`

Isso permite que você verifique se um elemento é atualmente inválido.

Um elemento é inválido se tiver um atributo aria-invalid sem valor ou com valor "true", ou se o resultado de checkValidity() for falso.

## Exemplo

`<input data-testid="no-aria-invalid" />`

 `<input data-testid="aria-invalid" aria-invalid />`

 `<input data-testid="aria-invalid-value" aria-invalid="true" />`

 `<input data-testid="aria-invalid-false" aria-invalid="false" />`

`<form data-testid="valid-form">`
  `<input />`
`</form>`

`<form data-testid="invalid-form">`
  `<input required />`
`</form>`

***

`expect(getByTestId('no-aria-invalid')).not.toBeInvalid()`

`expect(getByTestId('aria-invalid')).toBeInvalid()`

`expect(getByTestId('aria-invalid-value')).toBeInvalid()`

`expect(getByTestId('aria-invalid-false')).not.toBeInvalid()`

`expect(getByTestId('valid-form')).not.toBeInvalid()`

`expect(getByTestId('invalid-form')).toBeInvalid()`
