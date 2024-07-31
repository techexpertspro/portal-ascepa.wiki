#  <img  align="center" alt="Cypress" src="https://img.shields.io/badge/-cypress-%23E5E5E5?style=for-the-badge&logo=cypress&logoColor=058a5e" />1.  O que é Cypress ? Por que Cypress ?
Cypress é uma ferramenta de teste front-end de última geração criada para a web moderna. Abordamos os principais pontos problemáticos que desenvolvedores e engenheiros de QA enfrentam ao testar aplicativos modernos.

Nós possibilitamos:

* [Configurar testes](https://docs.cypress.io/guides/overview/why-cypress#Setting-up-tests)
* [Escrever testes](https://docs.cypress.io/guides/overview/why-cypress#Writing-tests)
* [Executar testes](https://docs.cypress.io/guides/overview/why-cypress#Running-tests)
* [Testes de depuração](https://docs.cypress.io/guides/overview/why-cypress#Debugging-tests)

O Cypress é mais frequentemente comparado ao Selenium; no entanto, o Cypress é fundamentalmente e arquitetonicamente diferente. O Cypress não é limitado pelas mesmas restrições do Selenium.

Isso permite que você escreva testes mais rápidos , fáceis e confiáveis
### 1.1 Quem usa Cypress 
Nossos usuários geralmente são desenvolvedores ou engenheiros de controle de qualidade que criam aplicativos web usando estruturas JavaScript modernas.

O Cypress permite que você escreva todos os tipos de testes:

* [Testes de ponta a ponta](https://docs.cypress.io/guides/end-to-end-testing/writing-your-first-end-to-end-test)
* [Testes de componentes](https://docs.cypress.io/guides/component-testing/overview)
* Testes de integração
* Testes unitários

O Cypress pode testar qualquer coisa que seja executada em um navegador.

## 2. Executando Testes e2e :microscope::test_tube:

Testes E2E verificam se o fluxo de uma aplicação está funcionando como esperado, do começo ao fim. Eles simulam interações do usuário com a aplicação e validam se todos os componentes estão funcionando corretamente juntos.

**Benefícios do Teste E2E com Cypress:**
1. Simulação Realista: Os testes E2E com Cypress simulam como um usuário real interagiria com a aplicação, clicando em botões, preenchendo formulários e navegando entre páginas.
1. Depuração Rápida: Cypress oferece ferramentas de depuração robustas, permitindo que os desenvolvedores inspecionem facilmente o estado da aplicação em qualquer ponto do teste.
1. Automação Completa: Os testes podem ser completamente automatizados, sendo executados em ambientes de integração contínua para garantir que novas alterações no código não quebrem a funcionalidade existente.
1. Feedback Imediato: Cypress proporciona feedback rápido durante o desenvolvimento, ajudando os desenvolvedores a identificar e corrigir problemas mais rapidamente.
---

### 2.1 Executando Testes e2e pela ferramenta CYPRESS com INTERFACE:

###### Comando para execução no console
```
npx nx e2e e2e --watch
```

![image](https://github.com/FelipeDuarteLuna/painel-administrativo/assets/29357935/511bce50-bc07-4360-8a88-018c8ad07d26)

---
#### 2.2 Executando Testes e2e pela ferramenta CYPRESS localmente sem interface:

###### Comando para execução no console
```
nx run e2e:e2e
```

![image](https://github.com/FelipeDuarteLuna/painel-administrativo/assets/29357935/504f4c70-4110-4e89-aa97-a22b4c44fc0e)

## 3. Documentação :memo:

🔗 [Cypress docs: Guia de Referencia](https://docs.cypress.io/guides/overview/why-cypress)