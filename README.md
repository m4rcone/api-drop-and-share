# Drop & Share - Server (Node.js)

Trata-se de um servidor `Node.js` feito com `Fastify` para lidar com upload de imagens, utilizando boas práticas.

🎨 Front-end: https://github.com/m4rcone/drop-and-share-web

Quis implementar nesse projeto 7 requisitos para praticar/estudar:

- Docker Compose
- Deploy na AWS (Lightsail)
- CI/CD (GitHub Actions)
- Testes automatizados (Vitest)
- PostgreSQL + ORM (Drizzle)
- Error handling
- Documentação (Swagger/API Reference)

## Rotas

https://drop-and-share-server.app.br/docs -> Documentação das rotas

- POST `/uploads` -> Faz o upload de uma imagem
- GET `/uploads/:id` -> Pega os dados de um upload
- POST `/migrations` -> Roda as migrations. (necessita `migration-secret` no cabeçalho da requisição

## Uploads

Fluxo de criação de um upload começa na requisição para o endpoint `/uploads` enviando o arquivo no corpo da requisição.
O arquivo deve ter no máximo `2 MB` e ser dos tipos: `JPEG`, `JPG`, `PNG`, `GIF` ou `WEBP`.

O próximo passo é o upload do arquivo em um bucket `R2` da `Couldflare`, onde eu gero um `uniqueFileName` para servir de identificador lá no bucket.
Com o upload realizado, é possível montar a URL do arquivo com o `uniqueFileName` + a URL pública do bucket.

Depois é feito a criação do upload no banco de dados, salvando a URL do arquivo junto com outras informações.

## Expira em 24 horas

Criei uma regra no bucket para excluir os uploads em 1 dia. Com isso, na hora da criação do upload, uma das informações enviadas é o campo `expire_at` onde eu defino 24 horas, pra identificar quando a imagem não está mais disponível.

Quando é feito a requisição para buscar os dados de um upload, o front-end pode ter um controle se a imagem está ou não disponível.

## Migrations

Para rodar as migrations em produção, decidi criar o endpoint `/migrations` que necessita informar no cabeçalho da requisição o `migration-secret`. Esse valor é comparado com o salvo no arquivo `.env` do servidor.

## Error handling

Criei 4 erros customizados e um `handler` para lidar com as respostas das requisições em caso de erros: `InternalServerError`, `ValidationError`, `UnauthorizedError` e `NotFoundError`.

## CI/CD

Criei um pipeline de `CI` com a `branch main` protegida, ou seja, só pode realizar alterações na branch main através de pull requests.
Além disso, criei 2 `workflows` no `GitHub Actions`, um para `linting` e outro para `testes automatizados`, habilitando o `merge` apenas se passar com sucessos em ambos.

Para possibilitar o workflow dos meus testes automatizados, meu script `test` precisaria rodar simultaneamente o servidor e os testes, para isso usei a bilbioteca `concurrently`.

```json
"test": "npm run services:up && npm run services:wait:database && npm run database:migrate && concurrently --names Dev,Vitest --hide Dev --kill-others --success command-Vitest \"tsx watch --env-file=.env src/server.ts\" \"vitest run --reporter=verbose\"",
```

Também precisei criar um `orchestrator` para os testes, onde antes de cada suíte de testes `beforeAll`, vai segurar a execução até o servidor estar no ar, para aí sim liberar a execução dos testes.
Isso é necessário para o script acima funcionar, já que os dois processos (dev e test) rodam simultaneamentes.

```ts
import retry from "async-retry";

async function waitForAllServices() {
  await waitForWebService();

  async function waitForWebService() {
    return retry(fetchStatusPage, {
      retries: 100,
      maxTimeout: 1000,
    });

    async function fetchStatusPage() {
      const response = await fetch("http://localhost:3000/health");
      if (response.status !== 200) {
        throw Error();
      }
    }
  }
}

const orchestrator = {
  waitForAllServices,
};

export default orchestrator;
```

## Deploy na AWS

Foi criada uma instância de servidor Node.js na Lightsail, onde para configurar o ambiente utilizei a imagem `Node.js Packaged by Bitnami`, que já vem pré-configurada com Node.js, Apache, Python e Redis.

A escolha dessa imagem facilitou o processo de deploy, pois não foi necessário realizar a instalação manual de cada componente.
A instância já vem otimizada para produção, com portas não essenciais bloqueadas por padrão, o que aumenta a segurança.

Além disso, a integração com `Let's Encrypt` permitiu configurar `certificados SSL` automaticamente, garantindo que a aplicação fosse disponibilizada de forma segura via `HTTPS` sem grandes esforços adicionais, apenas segui a documentação da Bitnami.
