O [jest-axe](https://www.npmjs.com/package/jest-axe) é uma biblioteca que extende as funcionalidades do framework de testes **Jest**.
Com ele é possível criar testes em seu componente, garantindo que ele não possua violações de acessibilidade.

## ⚠️✋ Atenção: Ela não garante que o que foi construído é acessível
A equipe de acessibilidade do GDS descobriu que apenas [cerca de 30% dos problemas são encontrados por testes automatizados](https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage).

Ferramentas como o jest-axe são semelhantes a [linters de código](https://en.wikipedia.org/wiki/Lint_%28software%29) como [eslint](https://eslint.org/) ou [stylelint](https://stylelint.io/) : eles podem encontrar problemas comuns, mas não podem garantir que o que você cria funcione para os usuários.

Você também precisará:

- testar sua interface com as [tecnologias assistivas usadas por usuários reais](https://www.gov.uk/service-manual/technology/testing-with-assistive-technologies#when-to-test) (veja também [os resultados da pesquisa do WebAIM](https://webaim.org/projects/screenreadersurvey8/#primary) ).
- incluir pessoas com deficiência na pesquisa de usuários.

### Verificações que não funcionam no jest-axe
As verificações de contraste de cores não funcionam em JSDOM, portanto são desativadas no jest-axe.

## Utilização: 
Certifique-se de que o módulo que está trabalhando possui o import no arquivo `test-setup.ts`:
```test.setup.ts
import 'jest-preset-angular/setup-jest';
```

Nos componentes que for trabalhar, basta criar um teste para garantir que ele não possui violações de acessibilidade:
```test.setup.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { axe } from 'jest-axe'; // Importe a lib no seu teste
import { AppComponent } from './app.component';

describe('AppComponent', () => {
  let fixture: ComponentFixture<AppComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [AppComponent],
      providers: [provideRouter([])],
    }).compileComponents();

    fixture = TestBed.createComponent(AppComponent);
    fixture.detectChanges();
  });

  // Testando acessibilidade
  it('should not have a11y violations', async () => {
    const results = await axe(fixture.nativeElement);
    expect(results).toHaveNoViolations();
  });
});
```

Caso haja uma violação, o teste irá falhar dando mais informações. No exemplo abaixo, foi detectado o uso de uma `<img>` sem o atributo `alt`:
![image](https://github.com/techexpertspro/portal-ascepa/assets/21269337/39d1e7a8-31b4-413f-b232-9d2218827946)
