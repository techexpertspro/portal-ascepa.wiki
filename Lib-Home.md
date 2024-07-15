# Introdução
A lib `home` foi criada para proporcionar uma melhor separação de responsabilidades e melhorar a performance no sistema CI/CD do projeto Portal ASCEPA. Este módulo contém todos os componentes relacionados à página inicial da aplicação.

## Como foi criada
A lib `home` foi gerada utilizando o generator do projeto, com o seguinte comando:

`npx nx generate @portal-ascepa/angular-plugin:module --name=home`

## Estrutura da Lib
A estrutura inicial da lib `home` é a seguinte:

```
home/
├── src/
│   ├── lib/
│   │   └── home/
│   │       ├── home.component.html
│   │       ├── home.component.scss
│   │       ├── home.component.spec.ts
│   │       ├── home.component.ts
│   ├── index.ts
├── test-setup.ts
├── .eslintrc.json
├── README.md
├── jest.config.ts
├── project.json
├── tsconfig.json
├── tsconfig.lib.json
└── tsconfig.spec.json
```

## Componentes
* HomeComponent: Este é o componente principal da página inicial. Inicialmente, este componente não contém nenhuma implementação, mas servirá como o ponto de partida para o desenvolvimento da interface da página inicial.

## README.md
O arquivo `README.md` foi gerado automaticamente com uma breve descrição da lib. Este arquivo deve ser atualizado conforme novos componentes e funcionalidades sejam adicionados à lib `home`.

## Próximos Passos
1. Implementar funcionalidades no HomeComponent: Adicionar o conteúdo necessário para a página inicial.
2. Criar testes unitários: Desenvolver testes unitários para garantir a funcionalidade dos componentes.
3. Documentar a lib: Continuar atualizando o `README.md` e outras documentações conforme a lib evolui.

## Conclusão
A criação da lib `home` é um passo importante para melhorar a modularidade e a performance do projeto Portal ASCEPA. Com uma estrutura inicial clara e uma definição de tarefas futuras, estamos bem posicionados para continuar o desenvolvimento de uma página inicial robusta e bem documentada.