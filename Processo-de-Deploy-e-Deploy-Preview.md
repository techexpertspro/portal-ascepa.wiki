### O que é a Vercel

Vercel é uma plataforma para desenvolvedores que fornece as ferramentas, fluxos de trabalho e infraestrutura necessários para criar e implantar seus aplicativos web mais rapidamente, sem a necessidade de configuração adicional.

A Vercel oferece suporte imediato a estruturas de front-end populares , e sua infraestrutura escalável e segura é distribuída globalmente para fornecer conteúdo de data centers próximos aos seus usuários para velocidades ideais.

Durante o desenvolvimento, a Vercel fornece ferramentas para colaboração em tempo real em seus projetos, como pré-visualização automática e ambientes de produção, além de comentários sobre implantações de pré-visualização.

### O que é e como funciona o Deploy Preview

As implantações de visualização permitem que você visualize alterações no seu aplicativo em uma implantação ativa sem mesclar essas alterações na ramificação de produção do seu projeto Git.

As implantações de visualização permitem que você visualize as alterações no seu aplicativo em uma implantação ao vivo sem mesclar essas alterações no branch de produção do seu projeto Git. Os membros da sua equipe e as pessoas com quem você compartilha suas visualizações podem dar feedback sobre essas alterações com Comentários, e habilitado.

### Como o Deploy e Deploy Preview estão configurados na Pipeline de CI/CD
Foca mudanças nos fluxos de trabalho do GitHub Actions para aprimorar o pipeline de CI/CD. As mudanças incluem adicionar permissões ao buildtrabalho, adicionar um novo Deploy previewtrabalho no ci.ymlarquivo e introduzir um novo deploy.ymlarquivo de fluxo de trabalho para implantação no Vercel.

Permissões e visualização de implantação:

[.github/workflows/ci.yml](https://github.com/techexpertspro/portal-ascepa/pull/49/files#diff-b803fcb7f17ed9235f1e5cb1fcd2f5d3b2838429d4368ae4c57ce4436577f03fR46-R49): Permissões adicionadas writepara `contents`, `issues`, e `pull-requests` para o `build` trabalho. Essa alteração permite que o trabalho faça as modificações necessárias durante o processo de construção. 

[.github/workflows/ci.yml](https://github.com/techexpertspro/portal-ascepa/pull/49/files#diff-b803fcb7f17ed9235f1e5cb1fcd2f5d3b2838429d4368ae4c57ce4436577f03fR65-R76): Introduziu um novo Deploy preview trabalho que usa `amondnet/vercel-action@v20` para implantar uma versão de pré-visualização do aplicativo. A URL de pré-visualização é então ecoada para uso posterior.

Uma visualização de implantação é criada sempre que o branch recebe um novo commit
imagem

![image](https://github.com/user-attachments/assets/41c7ad8b-f7aa-420c-88da-a39af89ae6d7)


### Links e referências

* [Site oficial do Vercel](https://vercel.com/)
* [Implantando no Vercel de uma organização gratuitamente usando ações do GitHub](https://gist.github.com/ky28059/1c9af929a9030105da8cf00006b50484)
* [Visão geral das implantações de pré-visualização](https://vercel.com/docs/deployments/preview-deployments#preview-deployments-overview)
