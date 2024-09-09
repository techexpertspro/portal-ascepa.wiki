# 📖 Documentação de Configuração do Storybook para Nx
## 📌 Objetivo
O objetivo desta integração é utilizar o Storybook para documentar, visualizar e testar componentes de forma isolada dentro do projeto Nx. Isso facilita o desenvolvimento de componentes reutilizáveis e melhora a comunicação, permitindo a visualização dos componentes em um ambiente independente.

## 🛠️ Passos para Configurar o Storybook
1. Instalar o Plugin do Nx para o Storybook
<br>Primeiro, certifique-se de que está no diretório raiz do seu projeto Nx e execute o comando abaixo para adicionar o suporte do Storybook:
``` nx add @nx/storybook ```
<br>Este comando irá configurar o workspace para suportar o Storybook, instalando as dependências necessárias e preparando o ambiente.

2. Gerar a Configuração do Storybook para o Módulo shared-ui
<br> Para configurar o Storybook especificamente para o módulo shared-ui, utilize o seguinte comando: <br> ```nx g @nx/angular:storybook-configuration shared-ui```
<br>Esse comando vai gerar os arquivos de configuração do Storybook, incluindo:

* .storybook/main.ts - Configurações principais do Storybook, como addons e entradas.
* .storybook/preview.ts - Configurações globais e decorators para o Storybook.
* .storybook/tsconfig.json - Arquivo de configuração do TypeScript específico para o Storybook.
3. Rodar o Storybook
<br> Para iniciar o Storybook e visualizar seus componentes, execute:
``` npx nx storybook shared-ui ``` 
<br> O comando irá iniciar um servidor de desenvolvimento do Storybook, geralmente acessível em http://localhost:4400.

## 📜 Como Adicionar Histórias
Para adicionar stories aos componentes do módulo shared-ui, crie arquivos com a extensão .stories.ts ao lado dos componentes correspondentes. Tome de exemplo básico o do componente abaixo:


``` <typescript>
import type { Meta, StoryObj } from '@storybook/angular';
import { CardComponent } from './card.component';
import { within } from '@storybook/testing-library';
import { expect } from '@storybook/jest';

const meta: Meta<CardComponent> = {
  component: CardComponent,
  title: 'CardComponent',
};
export default meta;
type Story = StoryObj<CardComponent>;

export const Primary: Story = {
  args: {
    title: 'title',
    subtitle: 'subtitle',
    description: 'description',
    badges: ['badge1', 'badge2'],
    buttonPrimary: 'buttonPrimary',
    buttonSecondary: 'buttonSecondary',
  },
};

export const Heading: Story = {
  args: {
    title: 'title',
    subtitle: 'subtitle',
    description: 'description',
    badges: ['badge1', 'badge2'],
    buttonPrimary: 'buttonPrimary',
    buttonSecondary: 'buttonSecondary',
  },
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    expect(canvas.getByText(/card works!/gi)).toBeTruthy();
  },
};
```

## 🔗 Links de Referência
* [Introdução ao Storybook por Vanessa Ortega](https://medium.com/@ortegavan/introdu%C3%A7%C3%A3o-ao-storybook-um-exemplo-pr%C3%A1tico-com-angular-394a1bf61b06)
* [Documentação Oficial do Storybook](https://storybook.js.org/docs/get-started/frameworks/angular?renderer=angular)
* [Setup para projetos NX](https://nx.dev/recipes/storybook/overview-angular)
* [Repositório Open Source](https://github.com/juntossomosmais/atomium/)

## ❓ Dúvidas Frequentes
### Como adicionar um addon ao Storybook? 
Para adicionar addons, edite o arquivo .storybook/main.ts e inclua o addon na propriedade addons. Exemplo para adicionar controles:

```
const config: StorybookConfig = {
  stories: ['../**/*.stories.@(js|jsx|ts|tsx|mdx)'],
  addons: ['@storybook/addon-essentials', '@storybook/addon-interactions'], //insira aqui
  framework: {
    name: '@storybook/angular',
    options: {},
  },
};
```

### O que fazer se o Storybook não iniciar?
Verifique se todas as dependências foram corretamente instaladas com npm install e revise os arquivos de configuração em busca de erros.