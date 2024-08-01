# Gerador de módulos do projeto
O gerador de módulos é uma funcionalidade que permite aos desenvolvedores criar novos módulos seguindo os padrões estabelecidos pelo projeto.

## Benefícios ao Utilizar o Gerador
- Consistência: Garante que todos os módulos sigam a mesma estrutura e padrões, facilitando a manutenção e leitura do código.
- Produtividade: Acelera o processo de criação de novos módulos, eliminando a necessidade de configurar manualmente cada um.
- Escalabilidade: Facilita a expansão do projeto com novos módulos de forma organizada e eficiente.

## Como Utilizar o Gerador
Para gerar um novo módulo, execute o comando no terminal:

```npx nx generate @portal-ascepa/angular-plugin:module --name=my-module```

 Substitua my-module pelo nome do seu módulo.

### Opções Extras
Além do nome do módulo, existem outras opções que você pode configurar ao gerar um novo módulo:

- directory: Define o diretório onde o módulo será criado.
- routing: Adiciona um módulo de roteamento ao novo módulo.

Para visualizar todas as opções disponíveis, recomenda-se o uso da extensão [Nx Console](https://marketplace.visualstudio.com/items?itemName=nrwl.angular-console) em seu VSCode.