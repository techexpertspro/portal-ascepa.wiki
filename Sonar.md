# Sonar: Um Scanner para o Seu Código
## **O que é o Sonar?**

Imagine o Sonar como um scanner de código. Ele analisa profundamente seu projeto, identificando problemas que podem afetar a qualidade, segurança e manutenibilidade do seu software. É como ter um segundo par de olhos experientes revisando cada linha de código, mas de forma muito mais rápida e eficiente.

## Por que usar o Sonar?

* **Qualidade garantida**: Identifica bugs, vulnerabilidades e "cheiros de código" (práticas que podem levar a problemas futuros), garantindo que seu código seja mais robusto e confiável.
* **Cobertura de testes**: Avalia se seus testes estão cobrindo o código adequadamente, evitando que novos bugs surjam.
* **Conformidade com normas**: Assegura que seu código está seguindo as melhores práticas e padrões de codificação, facilitando a colaboração e a manutenção.
* **Visibilidade total:** Oferece uma visão clara da saúde do seu projeto, permitindo que você acompanhe a evolução da qualidade do código ao longo do tempo.
* **Integração contínua:** Se integra facilmente com suas ferramentas de CI/CD, automatizando a análise do código e garantindo que os problemas sejam identificados rapidamente.

## Como funciona na prática?

* **Análise profunda:**  O Sonar "lê" seu código, buscando por problemas específicos, como duplicação de código, complexidade excessiva, comentários ausentes e muito mais.
* **Relatórios detalhados:** Ele gera relatórios completos, indicando os problemas encontrados, sua gravidade e a localização exata no código.
* **Visualização intuitiva:** Os resultados são apresentados de forma clara e visual, facilitando a compreensão e a resolução dos problemas.

## Quais os benefícios para você como programador?

* **Mais tempo para criar**: Ao automatizar a análise de código, você ganha mais tempo para se concentrar em novas funcionalidades e projetos.
* **Código mais limpo e organizado:**O Sonar ajuda a manter seu código organizado e fácil de entender, facilitando a colaboração com outros desenvolvedores.
* **Menos bugs:**A identificação precoce de problemas evita que bugs cheguem à produção, reduzindo o tempo gasto com correções. 
* **Aprendizado contínuo:** O Sonar sugere melhorias e te ajuda a aprender novas técnicas de programação.
Em resumo:

O SonarCloud é uma ferramenta indispensável para qualquer desenvolvedor que se preocupa com a qualidade do seu código. Ele te ajuda a criar software mais confiável, seguro e manutenível, além de te proporcionar uma visão clara da saúde do seu projeto.

## Como esta configurado no nosso projeto?

No SonarCloud foi criado um novo projeto: https://sonarcloud.io/project/overview?id=portal-ascepa

No projeto do SonarCloud, foram encontradas as chaves de autenticação (token e organização). Essas chaves foram utilizadas para autenticar o GitHub com o Sonar no arquivo de workflow.(ci.yaml)

**No GitHub Actions:**

Foi criado um arquivo de workflow no repositório GitHub (normalmente .github/workflows/sonarcloud-scan.yml).
Neste arquivo, você definirá as etapas do pipeline que executarão a análise do código.
Exemplo de um workflow YAML: [.github/workflows/sonarcloud-scan.yml](https://github.com/techexpertspro/portal-ascepa/pull/75/files#diff-5b3b26ce76855d3699afe092c42667c64caccf192c7d461893e35f2e910c3447)
```
name: Run SonarCloud analysis

on:
  push:
    branches:
      - main

jobs:
  sonarcloud:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Nx set SHAs
        uses: nrwl/nx-set-shas@v3

      - name: Load & cache dependencies
        uses: ./.github/actions/cached-deps

      - name: Test code
        run: npx nx run-many -t test --parallel=3 --configuration=ci --code-coverage --coverageReporters=lcov

      - name: Merge coverage
        run: node ./tools/scripts/merge-coverage.js

      - name: SonarCloud Scan
        uses: sonarsource/sonarcloud-github-action@master
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

```

**Explicando o workflow:**

* on: **push**: Define que o workflow será executado a cada push na branch main.
* **uses**: SonarSource/sonarcloud-github-action@master: Utiliza a action oficial do SonarCloud para executar a análise.
* **SONAR_TOKEN:** A chave de autenticação do SonarCloud é definida como uma variável secreta no GitHub.
* **Commit e Push**:
* Commita as alterações no seu repositório GitHub.
O GitHub Actions executa automaticamente o workflow e analisa o código.
As configurações do projeto foram adicionados ao arquivo [sonar-project.properties](https://github.com/techexpertspro/portal-ascepa/pull/75/files#diff-43ed9d31bea2a6d518d69836bcd1a8e6bd81bf4df96c4745792c220ca5aa549c)

## Links e Referências:

* https://www.ecommercebrasil.com.br/artigos/como-utilizar-o-sonarcloud-para-melhorar-a-qualidade-de-codigo-de-uma-aplicacao
* https://software.com.br/blog/entenda/sonarcloud-ou-sonarqube-orientacao-sobre-como-escolher-um-para-sua-equipe
* https://docs.sonarsource.com/sonarcloud/
