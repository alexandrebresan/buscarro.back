# buscarro.back

O BusCarro é um sistema de busca de anúncios de veículos. Este repositório contém a Web API em .NET e o serviço que coleta, normaliza e publica os anúncios de provedores externos.

## Guia rápido para a banca

A busca é pública. Entre em uma conta para salvar e consultar favoritos. [Abrir a demonstração do BusCarro](https://www.buscarro.app)

1. Busque um modelo de veículo. A página deve listar os anúncios correspondentes disponíveis no catálogo.
2. Aplique um filtro, como fabricante ou faixa de preço. Os anúncios exibidos devem respeitar o filtro selecionado.
3. Entre em uma conta, salve um anúncio e abra a lista de favoritos. O anúncio salvo deve aparecer na lista.

Para compilar o projeto e rodar os testes padrão com o SDK .NET 9, siga os comandos na seção [Restaurar, compilar e testar](#restaurar-compilar-e-testar).

Para experimentar a busca localmente, execute `GET /api/Vehicles` pelo Swagger. Uma busca com resultados requer um catálogo publicado no PostgreSQL. Para carregar anúncios dos dois provedores em um banco vazio, aplique as migrations e configure as credenciais da Carzin e da AutoDev. Consulte [Criar ou atualizar o banco](#criar-ou-atualizar-o-banco), [Rodar SeedSync Carzin](#rodar-seedsync-carzin), [Rodar o sincronizador versionado de catálogo](#rodar-o-sincronizador-versionado-de-catálogo) e [Rodar a API localmente](#rodar-a-api-localmente).

## Arquitetura

O projeto segue Clean Architecture, CQRS e MediatR.

- `src/Buscarro.Api`: controllers, configurações e entrada HTTP.
- `src/Buscarro.Application`: commands, queries, handlers, DTOs e interfaces de aplicação.
- `src/Buscarro.Domain`: entidades e interfaces do domínio.
- `src/Buscarro.Infrastructure`: integrações externas, persistência, repositories, contracts e Unit of Work.
- `src/Buscarro.CarzinSeedSync` preenche as correspondências de fabricantes, modelos e versões da Carzin.
- `src/Buscarro.CatalogSync.Worker` coleta anúncios da Carzin e da AutoDev e publica o catálogo no PostgreSQL.
- `tests/Buscarro.Tests`: testes unitários, de integração e de segurança de configuração.

## Autenticação e configuração do front-end

Autenticação com JWT, refresh token e Google. Configure `Jwt__Issuer`, `Jwt__Audience`, `Jwt__Secret` (mínimo de 32 bytes), `Google__ClientId` e as origens exatas em `Auth__AllowedOrigins__0` e `Cors__AllowedOrigins__0`. Fora de Development, a API exige certificado PFX com chave privada para Data Protection e a senha correspondente. Use variáveis de ambiente ou um gerenciador de segredos. Consulte os nomes de configuração no [exemplo da API](deploy/aws/api.env.example).

A única origem permitida do front-end é `https://www.buscarro.app`. Na AWS, configure `Auth__AllowedOrigins__0` e `Cors__AllowedOrigins__0` com essa URL no `api.env` existente e remova índices adicionais antigos (`__1`, `__2`, etc.), se houver. Recrie o contêiner da API com `sudo docker compose up -d --force-recreate api` na pasta de deploy. Para atualizar o ambiente publicado, edite as variáveis de ambiente, que sobrescrevem os índices correspondentes do JSON. No desenvolvimento local, remova também origens antigas de User Secrets ou de outras configurações que sobrescrevam essas listas.

Cookies de CSRF, refresh e vínculo do login Google usam `SameSite=None; Secure; HttpOnly; Path=/`, sem `Domain`, para permitir chamadas entre sites como `www.buscarro.app` e `buscarro.duckdns.org`. O front-end deve usar `credentials: "include"`, obter o token em `GET /api/auth/csrf` e enviar `X-CSRF-Token` e `Content-Type: application/json` nos POSTs de autenticação. A validação de origem e do token CSRF permanece obrigatória. Para alterar SameSite, publique uma nova imagem da API. Após o deploy, obtenha novamente o token CSRF e valide os cookies no navegador. Políticas de bloqueio de cookies de terceiros ainda podem impedir seu armazenamento. Publicar a API em HTTPS sob `api.buscarro.app` é uma alternativa para manter o front-end e a API no mesmo site.

## Requisitos

- [Git](https://git-scm.com/downloads).
- [.NET SDK 9.0](https://dotnet.microsoft.com/download).
- PostgreSQL local ou em contêiner privado na EC2 da faculdade.
- Ferramenta do Entity Framework Core 9.0.11.

```powershell
dotnet tool install --global dotnet-ef --version 9.0.11
```

## Configuração do banco

O projeto usa PostgreSQL via Npgsql.

Para desenvolvimento local, configure `src/Buscarro.Api/appsettings.Development.json` ou variáveis de ambiente:

```json
"ConnectionStrings": {
  "BuscarroDb": "Host=localhost;Port=5432;Database=BuscarroDb;Username=postgres;Password=postgres"
}
```

Na AWS, use uma string Npgsql em `ConnectionStrings__BuscarroDb` com `Host=postgres` e deixe `DATABASE_URL` sem definição. Consulte os arquivos de ambiente de exemplo em [deploy/aws](deploy/aws).

## Restaurar, compilar e testar

Execute na raiz do repositório. `Buscarro.sln` contém a aplicação e seus testes. `Buscarro.Benchmarks.sln` reúne os projetos de benchmark.

```powershell
dotnet restore .\Buscarro.sln
dotnet build .\Buscarro.sln --no-restore
dotnet test .\tests\Buscarro.Tests\Buscarro.Tests.csproj --no-restore
```

### Testes de integração com PostgreSQL

Os testes sem PostgreSQL incluem casos com EF Core InMemory e verificações do modelo e do DDL gerado. Os testes da categoria `PostgreSqlIntegration` usam PostgreSQL real para verificar migrations, restrições, índice GIN, locks, concorrência e fluxos de catálogo e autenticação.

Crie um banco local descartável com `test` no nome e use uma conta com permissão para criar esquemas. A fixture cria e remove um esquema isolado por teste. Ajuste o usuário e a senha do exemplo à sua instância local.

```powershell
$env:RUN_POSTGRES_INTEGRATION_TESTS = "true"
$env:TEST_DATABASE_URL = "Host=localhost;Port=5432;Database=buscarro_test;Username=buscarro_test;Password=SUBSTITUA_PELA_SENHA_LOCAL"
dotnet test .\tests\Buscarro.Tests\Buscarro.Tests.csproj --filter "Category=PostgreSqlIntegration"
```

O xUnit marca esses testes como ignorados com a mensagem `Integracao PostgreSQL real NAO EXECUTADA` e o motivo quando `RUN_POSTGRES_INTEGRATION_TESTS` está ausente ou tem valor diferente de `true`, quando `TEST_DATABASE_URL` está ausente ou é inválida, quando o nome do banco não contém `test` ou quando o host é remoto sem `ALLOW_REMOTE_TEST_DATABASE=true`. Se a configuração passar pela validação e a conexão falhar, o teste falha.

O GitHub Actions habilita esses testes com um serviço PostgreSQL dedicado no [workflow de verificação e deploy](.github/workflows/deploy-ec2.yml).

### Contrato transacional e retries

`IUnitOfWork.ExecuteInTransactionAsync` pode repetir uma tentativa que falhe antes do commit. Por isso, o delegate deve reler as entidades e os agregados do `DbContext` em cada invocação, sem reutilizar referências capturadas de uma tentativa anterior.

Uma exceção de `CommitAsync` deixa o resultado do commit desconhecido. A infraestrutura limpa o tracker e lança `TransactionCommitOutcomeUnknownException`, sem repetição automática. O chamador deve reconciliar o estado persistido por uma chave de idempotência, como a geração ou a publicação de destino, antes de decidir se deve tentar novamente.

## Criar ou atualizar o banco

Para aplicar as migrations localmente, informe a conexão de desenvolvimento por variável de ambiente. Se `DATABASE_URL` estiver definida, ela tem precedência para a ferramenta do EF Core.

```powershell
$env:ConnectionStrings__BuscarroDb = "Host=localhost;Port=5432;Database=BuscarroDb;Username=postgres;Password=SUBSTITUA_PELA_SENHA_LOCAL"
dotnet ef database update --project .\src\Buscarro.Infrastructure\Buscarro.Infrastructure.csproj --startup-project .\src\Buscarro.Api\Buscarro.Api.csproj
```

Na EC2, execute `docker compose --profile maintenance run --rm migrate` no diretório de implantação, com o PostgreSQL pronto para conexões e o `migrate.env` configurado. Faça backup antes de atualizar um banco existente.

## Rodar SeedSync Carzin

Execute o SeedSync antes da primeira sincronização de anúncios da Carzin. Ele preenche no PostgreSQL as correspondências entre códigos e nomes de fabricantes, modelos e versões da Carzin.

```powershell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST/DATABASE"
$env:Carzin__BaseUrl="https://carzin.com.br"
$env:Carzin__Token="TOKEN_DA_CARZIN"
$env:CarzinCatalog__ManufacturersPath="PATH_DE_MARCAS"
$env:CarzinCatalog__ModelsPath="PATH_DE_MODELOS"
$env:CarzinCatalog__VersionsPath="PATH_DE_VERSOES"

dotnet run --project .\src\Buscarro.CarzinSeedSync\Buscarro.CarzinSeedSync.csproj -c Release
```

## Rodar a API localmente

```powershell
dotnet run --project .\src\Buscarro.Api\Buscarro.Api.csproj
```

O perfil padrão `http` atende em `http://localhost:5294`. Para habilitar também `https://localhost:7175`, acrescente `--launch-profile https` ao comando. Em Development, o Swagger fica em `/swagger`. Os endpoints de saúde são `/health/live` e `/health/ready`.

## Rodar o sincronizador versionado de catálogo

O Worker coleta anúncios da Carzin e da AutoDev, valida as cargas e publica o catálogo no PostgreSQL. Configure os segredos no ambiente antes de executá-lo.

```powershell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST/DATABASE"
$env:Carzin__BaseUrl="https://carzin.com.br"
$env:Carzin__Token="TOKEN_DA_CARZIN"
$env:AutoDev__BaseUrl="https://api.auto.dev/"
$env:AutoDev__ApiKey="CHAVE_DA_AUTODEV"
dotnet run --project .\src\Buscarro.CatalogSync.Worker\Buscarro.CatalogSync.Worker.csproj -c Release
```

Por padrão, a primeira sincronização começa após 15 segundos. O Worker sincroniza a Carzin a cada 24 horas e a AutoDev a cada 48 horas. A limpeza roda a cada 24 horas. O Worker processa os provedores em sequência por meio de comandos MediatR. Um advisory lock de sessão impede duas sincronizações simultâneas do mesmo provedor.

O Worker consulta `POST /api/classified-search` da Carzin, com `token`, `type=1`, `page` e `results`, e `GET /listings` da AutoDev, com paginação e autenticação por chave de API. Para a AutoDev, converte preços de USD para BRL com a cotação de venda PTAX válida mais recente do Banco Central e converte a quilometragem de milhas para quilômetros. Grava lotes com o `COPY` binário do PostgreSQL e publica a nova versão após validar a geração completa. Falhas anteriores ao estado `Ready` ficam registradas como `Failed`. Falhas de publicação preservam a geração `Ready` para reconciliação.

Anúncios da AutoDev precisam informar cidade **e** estado. Antes da gravação, o normalizador rejeita valores nulos, vazios ou compostos apenas por espaços e registra os motivos `autodev_city_missing` e `autodev_state_missing` no resumo da validação. A regra se aplica aos anúncios da AutoDev nas próximas sincronizações do Worker atualizado, sem verificar a disponibilidade HTTP das fotos ou excluir registros já publicados. Se a carga ficar sem itens válidos ou perder mais de 50% dos itens válidos da versão anterior, o Worker bloqueia a publicação e mantém o catálogo anterior ativo. Esse percentual é o limite padrão configurável. Mantenha essa proteção ativa durante limpezas.

No início de cada sincronização da Carzin, o Worker lê as correspondências preenchidas pelo SeedSync e converte em memória os códigos de fabricantes, modelos e versões para os nomes gravados em `vehicle_catalog`.

A API consulta a publicação ativa no PostgreSQL para buscar anúncios e localizar o anúncio ao adicionar um favorito. A listagem de favoritos lê os registros já salvos pelo usuário.

Na resposta de busca, `publicationId` identifica a versão global e coerente do catálogo. O Worker usa `GenerationId` internamente para identificar a carga de um provedor.

Para gerar a imagem dedicada:

```powershell
docker build -f Dockerfile.catalog-sync -t buscarro-catalog-sync .
```

## Deploy manual na AWS da faculdade

O Docker Compose executa a API, o Worker, o PostgreSQL e o proxy HTTPS Caddy em uma EC2 com Ubuntu. As migrations e o SeedSync ficam no perfil `maintenance`. O front-end fica na Vercel. Após configurar os segredos e a conectividade, o deploy automático gera imagens ARM64 no GitHub Actions e as envia por SSH/Tailscale a cada push na `main`. O workflow atualiza apenas a API e o Worker, preservando o banco e os intervalos de sincronização. O provisionamento da AWS, as migrations e o SeedSync são manuais. [Compose de produção](deploy/aws/compose.yaml)

Gere as imagens no Windows com PowerShell 7 e Docker Desktop. Passe `-Version <versao>` e `-Platform linux/arm64` ou `linux/amd64`, conforme a EC2. [Script Build-AwsPackage.ps1](deploy/aws/scripts/Build-AwsPackage.ps1)

Transfira o pacote `artifacts/aws/<versao>` por SCP, importe `images.tar` com `docker load` e configure os arquivos `.env` e `<servico>.env` a partir dos exemplos. Mantenha as credenciais e o certificado fora do Git.

Para um banco novo, inicie `postgres`, execute `migrate`, execute `seed` com os caminhos reais da Carzin e inicie `worker`. Confirme a publicação dos dois provedores antes de iniciar `api` e `proxy`. Valide HTTPS, `/health/live` e `/health/ready`. Só depois altere o destino de `/api` na Vercel, preservando caminhos, cookies e cabeçalhos de autenticação.

Antes de atualizar, faça e teste um backup. Guarde uma cópia fora da EC2, junto do PFX e dos segredos de recuperação. [Script backup.sh](deploy/aws/scripts/backup.sh)

Pare a API e o Worker durante as migrations e preserve os volumes e a versão anterior das imagens. O rollback da aplicação mantém as migrations aplicadas. Nunca execute `docker compose down -v` em produção. Monitore a memória e o disco durante as cargas e alinhe qualquer aumento de capacidade com o professor.

## Observações

- Controllers devem permanecer finos e chamar os fluxos via MediatR.
- DTOs internos ficam em `src/Buscarro.Application/DTOs`.
- Contracts de provedores externos ficam em `src/Buscarro.Infrastructure/Contracts`.
- Integrações externas devem permanecer isoladas em `src/Buscarro.Infrastructure/Providers`.
- Não exponha DTOs externos diretamente pela API.

## Busca por IA e segredos

A rota `POST /api/AiSearch` usa Structured Outputs e converte o prompt em filtros canônicos antes de gerar a URL de busca. Configure a integração por variáveis de ambiente ou por um gerenciador de segredos.

```powershell
$env:OpenAI__ApiKey="<segredo>"
$env:OpenAI__Model="gpt-4o-mini"
$env:OpenAI__BaseUrl="https://api.openai.com"
```

O `ApiKey` dos arquivos `appsettings*.json` versionados deve permanecer vazio. Se uma chave real tiver sido versionada anteriormente, ela deve ser rotacionada imediatamente no provedor.
