# Styleguide do Projeto

## Introdução

Este Styleguide documenta os tokens de estilo e as classes utilitárias que devem ser usadas no projeto. Ele foi criado para garantir consistência visual e facilidade de manutenção do código CSS.

O styleguide abaixo é baseado no Figma do Projeto:
[Figma - Portal Ascepa](https://www.figma.com/design/3qawe9F2BwNxmGG87aWBzn/Portal-Ascepa?node-id=2097-38&t=VkZuV5miAPKfBpEM-0)

## Sumário

1. [Variáveis](#variáveis)
2. [Utilitários](#utilitários)
3. [Mixins](#mixins)
4. [Exemplos de Uso](#exemplos-de-uso)

## Variáveis

O arquivo **`_variables.scss`** contém tokens que serão utilizados no projeto. Para garantir consistência, utilize esses tokens ao escrever seu CSS.

### Fonte

```scss
@import url('https://fonts.googleapis.com/css2?family=Ubuntu:wght@400;700&display=swap');
```

### Cores

```scss
$color-primary: #015292;
$color-secondary: #666a7b;
$color-button-primary-bg: #f5ce3c;
$color-button-primary-text: #000000;
$color-button-secondary-bg: transparent;
$color-button-secondary-border: #666a7b;
$color-button-secondary-text: #000000;
```

### Configurações de Fontes

```scss
$font-size-h1: 2rem;
$font-size-h2: 1.5rem;
$font-size-h3: 1.25rem;
$font-size-body-l: 1rem;
$font-size-body-m: 0.875rem;
$font-size-body-p: 0.75rem;
```

### Tamanhos de Fonte

```scss
$font-size-h1: 2rem;
$font-size-h2: 1.5rem;
$font-size-h3: 1.25rem;
$font-size-body-l: 1rem;
$font-size-body-m: 0.875rem;
$font-size-body-p: 0.75rem;
```

### Outros Estilos

```scss
$border-radius: 4px;
$button-padding: 8px 16px;
```

### Configurações para Mobile

```scss
$mobile-grid-columns: 4;
$mobile-margin-left-right: 16px;
$mobile-margin-top: 12px;
$mobile-margin-bottom: 32px;
$mobile-column-gap: 16px;
```

### Configurações para Desktop

```scss
$desktop-grid-columns: 12;
$desktop-margin-left-right: 120px;
$desktop-margin-top: 12px;
$desktop-margin-bottom: 32px;
$desktop-column-gap: 16px;
```

## Utilitários
O arquivo **`_utilities.scss`** define classes utilitárias para margens e preenchimentos (padding), seguindo um estilo similar ao do Bootstrap.

### Classes de Margem (margin)

```scss
.m = margin
.mt = margin-top
.mb = margin-bottom
.mr = margin-right
.ml = margin-left
.mx = margin-right e margin-left
.my = margin-top e margin-bottom
```
### Classes de Preenchimento (padding)
```scss
.p = padding
.pt = padding-top
.pb = padding-bottom
.pr = padding-right
.pl = padding-left
.px = padding-right e padding-left
.py = padding-top e padding-bottom
```

### Exemplo de Classes Geradas
Para margens e preenchimentos, classes são geradas para valores em **rem** e **px**.

```scss
// Margins em rem

.m-1rem { margin: 1rem !important; }
.mt-1rem { margin-top: 1rem !important; }
// ... até .m-120rem

// Paddings em px

.p-1px { padding: 1px !important; }
.pt-1px { padding-top: 1px !important; }
// ... até .p-120px
```

## Mixins
Os mixins no arquivo **`_mixins.scss`** são utilizados para aplicar estilos complexos de forma consistente em diferentes componentes. Abaixo estão os mixins disponíveis no projeto:

### Estilos de Títulos

```scss
@mixin headline-1-style {
  font-weight: $font-weight-bold;
  font-size: $font-size-h1;
  color: $color-primary;
}

@mixin headline-2-style {
  font-weight: $font-weight-bold;
  font-size: $font-size-h2;
  color: $color-primary;
}

@mixin headline-3-style {
  font-weight: $font-weight-bold;
  font-size: $font-size-h3;
  color: $color-primary;
}
```

### Estilos de Texto Simples
```scss
// Tamanho 1rem, cores de acordo com o projeto

@mixin body-l-style {
  font-weight: $font-weight-regular;
  font-size: $font-size-body-l;
  color: $color-secondary;
}

// Tamanho 0.875rem, cores de acordo com o projeto
@mixin body-m-style {
  font-weight: $font-weight-regular;
  font-size: $font-size-body-m;
  color: $color-secondary;
}

// Tamanho 0.75rem, cores de acordo com o projeto

@mixin body-p-style {
  font-weight: $font-weight-regular;
  font-size: $font-size-body-p;
  color: $color-secondary;
}
```

### Estilos de Botões
```scss
// Botão Primário, de acordo com o projeto

@mixin button-primary-style {
  background-color: $color-button-primary-bg;
  color: $color-button-primary-text;
  border-radius: $border-radius;
  padding: $button-padding;
  border: none;
  font-size: $font-size-body-l;
  font-weight: $font-weight-bold;
  cursor: pointer;
  line-height: 1.5rem;

  &:hover {
    background-color: darken($color-button-primary-bg, 10%);
  }
}

// Botão Secunndário, de acordo com o projeto

@mixin button-secondary-style {
  background-color: $color-button-secondary-bg;
  color: $color-button-secondary-text;
  border-radius: $border-radius;
  padding: $button-padding;
  border: 1px solid $color-button-secondary-border;
  font-size: $font-size-body-l;
  cursor: pointer;
  line-height: 1.5rem;
}

```

### Tags e classes default
Configurações que estão no arquivo **`_globals.scss`** (De acordo com o figma do projeto):

```scss
// <h1>Headline 1</h1>

h1 {
  @include headline-1-style;
}

// <h2>Headline 2</h2>

h2 {
  @include headline-2-style;
}

// <h3>Headline 3</h3>

h3 {
  @include headline-3-style;
}

// Classes para textos (<p>, <span>, etc).

.body-l {
  @include body-l-style;
}

.body-m {
  @include body-m-style;
}

.body-p {
  @include body-p-style;
}
```

## Exemplos de Uso
### Exemplo de Uso das Classes Utilitárias em uma **div**
Aqui está um exemplo de como utilizar as classes utilitárias em uma div.

```html
<div class="m-2rem p-4px">
  Este é um exemplo de div com margin de 2rem e padding de 4px.
</div>
```

### Exemplo de Uso de Títulos
```html

<h1>Headline 1</h1>

<h2>Headline 2</h2>

<h3>Headline 3</h3>

<p class="body-l">
  Texto padrão tamanho 1rem
</p>

<span class="body-m">
  Texto simples tamanho  0.875rem
</span>

<span class="body-p">
  Texto pequeno tamanho 0.75rem
<span>
```

### Exemplo de Uso das Variáveis em um arquivo .scss:

```scss
button {
  background-color: $color-button-primary-bg; // Cor #f5ce3c
  color: $color-button-primary-text; //Cor  #000000
  border-radius: $border-radius; // Border Radius de 4px
  padding: $button-padding; // padding top/bottom 8px left/right 16px
  font-size: $font-size-body-l; // tamanho da fonte 1rem
  font-weight: $font-weight-bold; // fonte bold
  cursor: pointer; 
  line-height: 1.5rem;
  border: none;
}
```

### Exemplo de Uso de um mixin no meu arquivo **`.component.scss`**:

```scss
// app.component.scss

@import '../styles.scss';

// Caso você queira que seu botão ou sua classe tenha a configuração padrão do mixin de botão primário
button {
  @include button-primary-style;
}
```
