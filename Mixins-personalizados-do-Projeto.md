No Sass, os **mixins** são blocos reutilizáveis de código que permitem agrupar estilos CSS para serem **reutilizados** em diferentes partes do seu códico SCSS. Eles funcionam como funções, onde podemos definir estilos comuns e reutilizá-los em vários locais diferentes, podendo adicionar **parâmetros** para torná-los mais dinâmicos e garantir ainda mais possibilidades na sua utilização.
Para saber mais sobre **mixins** acesse a [documentação oficial do Sass sobre Mixins](https://sass-lang.com/documentation/at-rules/mixin/).

# Mixin personalizado _@transition_
- **Para que serve:** Utilizado para adicionar um estilo de `transition` padrão a **TODAS AS PROPRIEDADES** de um elemento no HTML.
- **Onde está:** _/src/scss/tokens/generic.scss_
- **Observações:**
  - Caso o elemento que será estilizado utilize a pseudo-classe `:hover` adicione o mixin fora do `:hover`, pois só assim o efeito do mixin funcionará tanto ao posicionar quanto ao remover o mouse. Do contrário o efeito ocorrerá apenas ao posicionar o mouse sobre o elemento.
  - O efeito só será aplicado às propriedades que tiverem seus valores modificados.

**Exemplo de uso:**

```
// component.html
<a class="button">Cadastrar atividade</a>

// component.scss
.button {
  font-size: 1rem;
  background-color: white;
  color: blue;
  @include transition; // FORMA CORRETA *
  
  &:hover {
    background-color: red;
    color: white;
  }
}

// * Propriedades background-color e color serão alteradas para red e white respectivamente. respeitando os comportamentos do mixin, conforme explicado em "Observações".

// component.scss
.button {
  [...]

  &:hover {
    background-color: red;
    color: white;
    @include transition; // FORMA ERRADA **
  }
}

// ** Propriedades background-color e color serão alteradas para red e white respectivamente respeitando os comportamentos do mixin, conforme explicado em "Observações".
```

# Mixin personalizado _@transitionIn_
- **Para que serve:** Utilizado para adicionar um estilo de `transition` padrão a **UM ATRIBUTO ESPECÍFICO** de um elemento no HTML, passando o nome da propriedade a ser afetada pelo efeito de transição do mixin.
- **Onde está:** _/src/scss/tokens/generic.scss_
- **Observações:**
  - Caso o elemento que será estilizado utilize a pseudo-classe `:hover` adicione o mixin fora do `:hover`, pois só assim o efeito do mixin transition funcionará tanto ao posicionar quanto ao remover o mouse. Do contrário o efeito ocorrerá apenas ao posicionar o mouse sobre o elemento.
  - Outras propriedades também podem ser modificadas no `:hover` ao usar esse mixin, porém elas não terão o efeito de transição. Para o caso onde todas as propriedade devem ser ter o efeito utilize o mixin _transition_.

**Exemplo de uso:**

```
// component.html
<a class="button">Cadastrar atividade</a>

// component.scss
.button {
  font-size: 1rem;
  background-color: white;
  color: blue;
  @include transitionIn(color);
  
  &:hover {
    background-color: red;
    color: white;
  }
}

// Acima um exemplo de como usar o efeito de transição apenas na propriedade `color `seguindo as características explicadas em "Observações".
```
