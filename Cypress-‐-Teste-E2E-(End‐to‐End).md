#  <img  align="center" alt="Cypress" src="https://img.shields.io/badge/-cypress-%23E5E5E5?style=for-the-badge&logo=cypress&logoColor=058a5e" /> O que é Cypress ? Por que Cypress ?
Cypress é uma ferramenta de teste front-end de última geração criada para a web moderna. Abordamos os principais pontos problemáticos que desenvolvedores e engenheiros de QA enfrentam ao testar aplicativos modernos.

Nós possibilitamos:

* [Configurar testes](https://docs.cypress.io/guides/overview/why-cypress#Setting-up-tests)
* [Escrever testes](https://docs.cypress.io/guides/overview/why-cypress#Writing-tests)
* [Executar testes](https://docs.cypress.io/guides/overview/why-cypress#Running-tests)
* [Testes de depuração](https://docs.cypress.io/guides/overview/why-cypress#Debugging-tests)

O Cypress é mais frequentemente comparado ao Selenium; no entanto, o Cypress é fundamentalmente e arquitetonicamente diferente. O Cypress não é limitado pelas mesmas restrições do Selenium.

Isso permite que você escreva testes mais rápidos , fáceis e confiáveis
#### Quem usa Cypress 
Nossos usuários geralmente são desenvolvedores ou engenheiros de controle de qualidade que criam aplicativos web usando estruturas JavaScript modernas.

O Cypress permite que você escreva todos os tipos de testes:

* [Testes de ponta a ponta](https://docs.cypress.io/guides/end-to-end-testing/writing-your-first-end-to-end-test)
* [Testes de componentes](https://docs.cypress.io/guides/component-testing/overview)
* Testes de integração
* Testes unitários

O Cypress pode testar qualquer coisa que seja executada em um navegador.

## Executando Testes e2e :microscope::test_tube:

Testes E2E verificam se o fluxo de uma aplicação está funcionando como esperado, do começo ao fim. Eles simulam interações do usuário com a aplicação e validam se todos os componentes estão funcionando corretamente juntos.

**Benefícios do Teste E2E com Cypress:**
1. Simulação Realista: Os testes E2E com Cypress simulam como um usuário real interagiria com a aplicação, clicando em botões, preenchendo formulários e navegando entre páginas.
1. Depuração Rápida: Cypress oferece ferramentas de depuração robustas, permitindo que os desenvolvedores inspecionem facilmente o estado da aplicação em qualquer ponto do teste.
1. Automação Completa: Os testes podem ser completamente automatizados, sendo executados em ambientes de integração contínua para garantir que novas alterações no código não quebrem a funcionalidade existente.
1. Feedback Imediato: Cypress proporciona feedback rápido durante o desenvolvimento, ajudando os desenvolvedores a identificar e corrigir problemas mais rapidamente.
---

### Executando Testes e2e pela ferramenta CYPRESS com INTERFACE:

###### Comando para execução no console
```
npx nx e2e e2e --watch
```

![image](https://github.com/FelipeDuarteLuna/painel-administrativo/assets/29357935/511bce50-bc07-4360-8a88-018c8ad07d26)

---
### Executando Testes e2e pela ferramenta CYPRESS localmente sem interface:

**Natureza do Teste:**
1. Teste de Ponta a Ponta (E2E):

* Simulação Real: Embora não mostre a interface diretamente no código, o Cypress está automatizando uma interação real de usuário, visitando uma URL e verificando o conteúdo do site.
* Integração: Testa a aplicação como um todo, verificando se a interface do usuário, o servidor, e o banco de dados (se houver) estão funcionando corretamente juntos.

2. Por que não há Interface no Código?:

O Cypress usa uma API de comandos (cy.visit(), cy.get(), etc.) para interagir com a interface web de forma automatizada. A interface é visualizada no navegador quando o teste é executado, mas não é visível diretamente no código.

###### Comando para execução no console
```
nx run e2e:e2e
```

![Portal_Ascepa_Cypress_Teste_E2E_Fdl](https://github.com/user-attachments/assets/b1472a48-6b9a-41a9-b0f5-0baec7cde7cf)


![image](https://github.com/user-attachments/assets/ed3b3f47-ae3c-4c92-bd54-a3d2c2ba53f3)

![image](https://github.com/user-attachments/assets/a3b4e566-d98d-4eef-bd18-5aff13030e9c)


## Documentação :memo:

🔗 [Cypress docs: Guia de Referencia](https://docs.cypress.io/guides/overview/why-cypress)