O Nx possui uma ferramenta que lê e automatiza a migração de todas as dependências do repositório (Nx Migrations).

[Guia da documentação oficial](https://nx.dev/features/automate-updating-dependencies)

## Steps para executar as migrations

### 1. Rodar o comando `migrate`

```
npx nx migrate latest
```
O Nx vai analisar todas as dependências e trocar para as últimas versões

### 2. Rodar as migrations
```
npx nx migrate --run-migrations
```
As novas versões serão atualizadas. Verificar se todos os processos foram executados com sucesso.


### 3. Remover o arquivo `migrations.json`
Uma vez que as dependências foram atualizadas, não há a necessidade de commitar este arquivo.

### 4. Projeto atualizado 🥳 
Agora é só abrir um Pull Request com sua branch!