## O que é CI/CD

O propósito da abordagem de CI/CD, sigla em inglês para integração e entrega/implantação contínuas, é otimizar e acelerar o ciclo de vida de desenvolvimento de software.

CI/CD (Continuous Integration/Continuous Deployment) é uma prática de desenvolvimento de software, que visa automatizar e melhorar a integração e implementação de código, em um ambiente que pode ou não haver muitos programadores trabalhando na mesma base de código, melhorando a qualidade, velocidade, e a eficiência no processo de desenvolvimento de software.

* ### O que é CI:
Integração continua (CI - Continuous Integration) é o processo de unificar o código gerado por diferente membros do projeto, varias vezes ao dia de forma automatizada, onde cada integração passa por uma sequencia de processos, podendo ser desde verificação de testes automatizados a padronização do código, com a finalidade de garantir uma maior qualidade do sistema, e evitando que bugs sejam implementados em produção com menor frequência.

* ### O que é CD: 
Implementação continua (CI - Continuous Deployment) é o processo de automação, onde garante que o código sempre esteja pronto para deploy(implantação) em um ambiente de homologação ou produção de forma automática, o mesmo assim que algum novo código é integrado pode executar processos de teste, e verificação no código, e quando todos os processos passam automaticamente é efetuado o deploy no ambiente configurado, tornando o processo de entrega de novas funcionalidades ou correções de bugs mais rápidas e repetitiva, garantindo que o código passe por uma esteira de verificações antes de ir para o ambiente de homologação ou produção.

## O que é Github Actions
É uma plataforma de integração continua (CI/CD) dentro de repositórios do GitHub que permite automatizar sua compilação, testes e pipeline de produção. Possibilitando criar fluxos de trabalho que podem testar cada pull request no seu repositório ou implantar pull requests mesclados diretamente em produção, diversas configurações para melhorar seu processo de CI/CD.

## Quais benefícios ele proporciona para o projeto
* Automatização de Processos (testes e deploy)
* Revisão de Código
* Entrega Rápida
* Detecção Adiantada de Problemas
* Melhoria da Colaboração
* Maior Confiança do Cliente
* Redução de Riscos
* Melhoria da Visibilidade no Processo de Implantação
* Implantação Controlada
* Ambientes Reprodutíveis
* Rastreamento e Monitoramento

## Como ele está configurado no projeto
Na raiz do projeto, temos um diretório ".github", onde estão localizados arquivos ".yml" referentes ao CI/CD.
- cy.yml: Setup do Github CI/CD, onde declaramos qual Sistema Operacional a nossa máquina terá, e quais passos nosso CI deve seguir para realizar o CD.
- deploy.yml: Setup para deploy na [Vercel](https://vercel.com/)
- sonarcloud-scan.yml: Setup para o [Sonar](https://sonarcloud.io/) onde temos Cobertura de código, code smells, vulnerabilidades, cobertura de código por testes unitários.

## Links e referências
* [RedHat - O que é CI/CD?](https://www.redhat.com/pt-br/topics/devops/what-is-ci-cd)
* [Hugo Habbema - Desvendando CI/CD](https://medium.com/@habbema/desvendando-ci-cd-b56f515ddd20)
* [DIO Community - O que é e para que serve o CI/CD GIT?](https://www.dio.me/articles/o-que-e-e-para-que-serve-o-cicd-git)
* [GitHub - Entendendo o GitHub Actions](https://docs.github.com/pt/actions/learn-github-actions/understanding-github-actions)