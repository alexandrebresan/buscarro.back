# Buscarro - Diagramas de Arquitetura

## 1. Diagrama de Entidade-Relacionamento (DER)

```mermaid
erDiagram
    Users ||--o{ FavoriteVehicles : "possui"
    Users ||--o{ UserSessions : "possui"
    Users ||--o{ UserExternalLogins : "possui"
    UserSessions ||--o{ RefreshTokens : "possui"
    CatalogGeneration ||--o{ VehicleCatalogItem : "contem"
    CatalogGeneration ||--o| ProviderCatalogCurrent : "referenciado como Current"
    CatalogGeneration ||--o| ProviderCatalogCurrent : "referenciado como Previous"
    ProviderCatalogCurrent }o--o| CatalogPublication : "referencia ultima"
    VehicleProviderManufacturer ||--o{ VehicleProviderModel : "possui"
    VehicleProviderModel ||--o{ VehicleProviderVersion : "possui"

    Users {
        Guid Id PK
        string Name "max 120"
        string Email "max 256, unique"
        string PasswordHash "max 512, nullable"
        bool PasswordLoginEnabled "default true"
        DateTime CreatedAtUtc
        string NormalizedEmail "computed"
    }

    FavoriteVehicles {
        Guid Id PK
        Guid UserId FK
        string ExternalId "max 160"
        string Provider "max 80"
        string Title "max 300"
        string Brand "max 120"
        string Model "max 120"
        string Version "max 160"
        int Year
        int Mileage
        int Doors "nullable"
        bool Armored "nullable"
        string Fuel "max 80"
        string Transmission "max 80"
        string Color "max 80"
        decimal Price "18,2"
        string City "max 120"
        string State "max 80"
        string Url "max 1000"
        string ImageUrl "max 1000"
        DateTime CreatedAtUtc
    }

    UserSessions {
        Guid Id PK
        Guid UserId FK
        DateTime CreatedAtUtc
        DateTime ExpiresAtUtc
        DateTime RevokedAtUtc "nullable"
        string RevocationReason "max 64, nullable"
        string AuthenticationMethod "max 32"
        DateTime AuthenticatedAtUtc
    }

    RefreshTokens {
        Guid Id PK
        Guid SessionId FK
        string TokenHash "max 64, unique"
        DateTime CreatedAtUtc
        DateTime ExpiresAtUtc
        DateTime UsedAtUtc "nullable"
        DateTime RevokedAtUtc "nullable"
        Guid SuccessorId "nullable"
    }

    UserExternalLogins {
        Guid Id PK
        Guid UserId FK
        string Provider "max 32, Google"
        string Subject "max 255"
        DateTime CreatedAtUtc
    }

    GoogleAuthChallenges {
        Guid Id PK
        string NonceHash "max 64"
        string BrowserBindingHash "max 64"
        DateTime ExpiresAtUtc
        DateTime UsedAtUtc "nullable"
    }

    CatalogGeneration {
        int Id PK
        string Provider "max 80, AK"
        int Status "Loading=0 Ready=1 Current=2 Previous=3 Failed=4"
        DateTimeOffset CreatedAtUtc
        DateTimeOffset UpdatedAtUtc
        DateTimeOffset ReadyAtUtc "nullable"
        DateTimeOffset ActivatedAtUtc "nullable"
        DateTimeOffset FailedAtUtc "nullable"
        int PageCount
        int SourceItemCount
        int ValidItemCount
        int InvalidItemCount
        int DuplicateItemCount
        string ChecksumSha256 "char 64, nullable"
        string ValidationSummaryJson "jsonb, nullable"
        string SanitizedError "max 2000, nullable"
    }

    VehicleCatalogItem {
        long Id PK
        int GenerationId FK
        string Provider FK "composta com GenerationId"
        string ExternalId "max 160"
        string Title "max 300"
        string TitleNormalized "max 300"
        string Brand "max 120, nullable"
        string BrandNormalized "max 120, nullable"
        string Model "max 120, nullable"
        string ModelNormalized "max 120, nullable"
        string Version "max 160, nullable"
        string VersionNormalized "max 160, nullable"
        int Year "nullable"
        int Mileage "nullable"
        int Doors "nullable"
        bool Armored "nullable"
        string Fuel "max 80, nullable"
        string FuelNormalized "max 80, nullable"
        string Transmission "max 80, nullable"
        string TransmissionNormalized "max 80, nullable"
        string Color "max 80, nullable"
        string ColorNormalized "max 80, nullable"
        decimal Price "18,2, nullable"
        string City "max 120, nullable"
        string CityNormalized "max 120, nullable"
        string State "max 80, nullable"
        string StateNormalized "max 80, nullable"
        string Url "max 1000, nullable"
        string ImageUrl "max 1000, nullable"
        tsvector SearchVector "GIN index, computed"
    }

    ProviderCatalogCurrent {
        string Provider PK "max 80"
        int CurrentGenerationId FK
        int PreviousGenerationId FK "nullable"
        int LastPublicationId FK "nullable"
        DateTimeOffset UpdatedAtUtc
    }

    CatalogPublication {
        int Id PK
        DateTimeOffset PublishedAtUtc
        int TotalCatalogCount
        int ProviderCount
    }

    VehicleProviderManufacturer {
        Guid Id PK
        string ProviderName "max 80"
        string ProviderCode "max 80"
        string Name "max 200"
        int VehicleType
        DateTime CreatedAtUtc
        DateTime UpdatedAtUtc
    }

    VehicleProviderModel {
        Guid Id PK
        Guid ManufacturerId FK
        string ProviderName "max 80"
        string ProviderCode "max 80"
        string Name "max 200"
        int VehicleType
        DateTime CreatedAtUtc
        DateTime UpdatedAtUtc
    }

    VehicleProviderVersion {
        Guid Id PK
        Guid ModelId FK
        string ProviderName "max 80"
        string ProviderCode "max 80"
        string Name "max 200"
        int VehicleType
        DateTime CreatedAtUtc
        DateTime UpdatedAtUtc
    }
```

### Observacoes do DER

**Entidades sem tabela propria (Value Objects / projecoes):**
- **Vehicle**: Classe de transferencia (nao mapeada) usada como projecao de leitura do catalogo ativo

**Relacionamentos por FK composta:**
- `VehicleCatalogItem → CatalogGeneration`: FK composta `(GenerationId, Provider)` referencia AK `(Id, Provider)` em `CatalogGeneration`
- `ProviderCatalogCurrent → CatalogGeneration`: FK composta `(CurrentGenerationId, Provider)` e `(PreviousGenerationId, Provider)` — ambas via AK

**Índices notaveis:**

| Tabela | Indice | Tipo |
|--------|--------|------|
| vehicle_catalog | ix_vehicle_catalog_search_vector | GIN (full-text search PostgreSQL) |
| vehicle_catalog | ux_vehicle_catalog_generation_provider_external | Unique (GenerationId, Provider, ExternalId) |
| vehicle_catalog | (GenerationId, StateNormalized, Price, Id) | Composite |
| vehicle_catalog | (GenerationId, BrandNormalized, ModelNormalized, VersionNormalized, Price, Id) | Composite |
| vehicle_catalog | (GenerationId, CityNormalized) | Composite |
| vehicle_catalog | (GenerationId, FuelNormalized, TransmissionNormalized, ColorNormalized) | Composite |
| catalog_generation | ix_catalog_generation_provider_status_created_at | Composite (Provider, Status, CreatedAtUtc) |
| FavoriteVehicles | (UserId, Provider, ExternalId) | Unique |
| Users | NormalizedEmail | Unique (coluna computada) |
| VehicleProviderManufacturers | (ProviderName, VehicleType, ProviderCode) | Unique |
| VehicleProviderModels | (ProviderName, VehicleType, ManufacturerId, ProviderCode) | Unique |
| VehicleProviderVersions | (ProviderName, VehicleType, ModelId, ProviderCode) | Unique |
| UserExternalLogins | (Provider, Subject) | Unique |
| UserExternalLogins | (UserId, Provider) | Unique |

**Constraints de CHECK notaveis:**

| Tabela | Constraint |
|--------|-----------|
| catalog_generation | `page_count >= 0 AND source_item_count >= 0 AND valid_item_count >= 0 AND invalid_item_count >= 0 AND duplicate_item_count >= 0` |
| catalog_generation | `checksum_sha256 IS NULL OR length(checksum_sha256) = 64` |
| provider_catalog_current | `previous_generation_id IS NULL OR current_generation_id <> previous_generation_id` |
| vehicle_catalog | `generation_id > 0` |
| vehicle_catalog | `year IS NULL OR year >= 0` |
| vehicle_catalog | `mileage IS NULL OR mileage >= 0` |
| vehicle_catalog | `price IS NULL OR price >= 0` |
| catalog_publication | `total_catalog_count >= 0 AND provider_count >= 0` |

---

## 2. Diagrama de Classes

### 2.1 Visao Geral da Arquitetura em Camadas

```mermaid
classDiagram
    direction TB

    %% ===== CONTROLLERS =====
    class VehiclesController {
        -IMediator _mediator
        +FindAll(VehicleCatalogSearchRequest, CancellationToken) IActionResult
    }

    class FavoritesController {
        -IMediator _mediator
        +List(CancellationToken) IActionResult
        +Add(AddFavoriteVehicleCommand, CancellationToken) IActionResult
        +Remove(Guid, CancellationToken) IActionResult
    }

    class AiSearchController {
        -IMediator _mediator
        +AiSearch(AiSearchRequest, CancellationToken) IActionResult
    }

    class AuthController {
        -IMediator mediator
        -AuthAntiforgeryService antiforgery
        +Csrf() IActionResult
        +Register(RegisterUserCommand) IActionResult
        +Login(LoginUserCommand) IActionResult
        +Refresh() IActionResult
        +Logout() IActionResult
        +GoogleChallenge() IActionResult
        +Google(GoogleLoginRequest) IActionResult
        +ReactivatePassword(ReactivatePasswordRequest) IActionResult
    }

    class GeneralController {
        -IMediator _mediator
        -ILogger _logger
        +ListCountries() IActionResult
        +ListStates(countries) IActionResult
        +ListCities(countries, states) IActionResult
        +ListManufacturers() IActionResult
        +ListModels(manufacturer) IActionResult
        +ListVersions(model, manufacturer) IActionResult
        +ListFuels() IActionResult
        +ListTransmissions() IActionResult
        +ListColors() IActionResult
    }

    %% ===== COMMANDS =====
    class RegisterUserCommand {
        <<record>>
        +string Name
        +string Email
        +string Password
    }

    class LoginUserCommand {
        <<record>>
        +string Email
        +string Password
    }

    class GoogleLoginCommand {
        <<record>>
        +string IdToken
        +Guid ChallengeId
        +string BrowserBinding
        +string Password
        +string DisplayName
    }

    class CreateGoogleChallengeCommand {
        <<record>>
        +string BrowserBinding
    }

    class RefreshSessionCommand {
        <<record>>
        +string RefreshToken
    }

    class LogoutSessionCommand {
        <<record>>
        +string RefreshToken
    }

    class ReactivatePasswordCommand {
        <<record>>
        +Guid UserId
        +Guid SessionId
        +string Password
    }

    class AddFavoriteVehicleCommand {
        <<record>>
        +string Provider
        +string ExternalId
    }

    class RemoveFavoriteVehicleCommand {
        <<record>>
        +Guid FavoriteId
    }

    class SynchronizeProviderCatalogCommand {
        <<record>>
        +string Provider
    }

    class CleanupCatalogCommand {
        <<record>>
        +DateTimeOffset AbandonedBeforeUtc
        +DateTimeOffset ReadyBeforeUtc
        +DateTimeOffset FailedBeforeUtc
    }

    class RollbackCatalogCommand {
        <<record>>
        +string Provider
        +int TargetGenerationId
    }

    %% ===== QUERIES =====
    class FindAllVehiclesQuery {
        <<record>>
        +VehicleCatalogSearchRequest Criteria
    }

    class AiSearchQuery {
        <<record>>
        +AiSearchRequest Request
    }

    class ValidateUserSessionQuery {
        <<record>>
        +Guid UserId
        +Guid SessionId
    }

    class ListFavoriteVehiclesQuery {
    }
    class ListCountriesQuery { }
    class ListStatesQuery { +List~string~ Countries }
    class ListCitiesQuery { +List~string~ Countries +List~string~ States }
    class ListManufacturersQuery { }
    class ListModelsQuery { +string Manufacturer }
    class ListVersionsQuery { +string Model +string Manufacturer }
    class ListFuelsQuery { +string Manufacturer +string Model }
    class ListTransmissionsQuery { +string Manufacturer +string Model }
    class ListColorsQuery { +string Manufacturer +string Model }

    %% ===== HANDLERS =====
    class RegisterUserHandler {
        -IUserRepository _users
        -IAuthSessionRepository _sessions
        -IPasswordHasherService _hasher
        -IUnitOfWork _uow
        -ISessionIssuer _issuer
        +Handle(RegisterUserCommand) SessionResult
    }

    class LoginUserHandler {
        -IUserRepository _users
        -IAuthSessionRepository _sessions
        -IPasswordHasherService _hasher
        -IUnitOfWork _uow
        -ISessionIssuer _issuer
        +Handle(LoginUserCommand) SessionResult
    }

    class GoogleLoginHandler {
        -IUserRepository _users
        -IAuthSessionRepository _sessions
        -IUnitOfWork _uow
        -ISessionIssuer _issuer
        -IGoogleTokenValidator _validator
        -IPasswordHasherService _hasher
        -IRefreshTokenGenerator _generator
        -TimeProvider _clock
        +Handle(GoogleLoginCommand) SessionResult
    }

    class AddFavoriteVehicleHandler {
        -ICurrentUserService _currentUser
        -IFavoriteVehicleRepository _favorites
        -IUnitOfWork _unitOfWork
        -IActiveVehicleCatalogReadService _readService
        +Handle(AddFavoriteVehicleCommand) FavoriteVehicleResponse
    }

    class FindAllVehiclesHandler {
        -IVehicleSearchReadService _searchService
        -VehicleCatalogSearchCriteriaNormalizer _normalizer
        +Handle(FindAllVehiclesQuery) FindAllVehiclesResponse
    }

    class AiSearchHandler {
        -IAiPromptInterpreter _aiInterpreter
        -ISemanticProfileDetector _profileDetector
        -VehicleSearchCriteriaMerger _criteriaMerger
        -VehicleSearchUrlBuilder _urlBuilder
        -VehicleSearchPromptContentAnalyzer _promptAnalyzer
        -IVehicleSearchTaxonomyProvider _taxonomyProvider
        +Handle(AiSearchQuery) AiSearchResponse
    }

    class SynchronizeProviderCatalogHandler {
        -IEnumerable~IVehicleCatalogSource~ _sources
        -IEnumerable~IVehicleCatalogItemNormalizer~ _normalizers
        -IProviderSynchronizationLock _lock
        -IVehicleCatalogBatchWriter _batchWriter
        -ICatalogSyncValidator _validator
        -ICatalogGenerationRepository _generations
        -IUnitOfWork _unitOfWork
        -ICatalogPublisher _publisher
        -ICatalogGenerationFailureRecorder _failureRecorder
        -TimeProvider _timeProvider
        +Handle(SynchronizeProviderCatalogCommand) CatalogSynchronizationResult
    }

    class SessionIssuer {
        -IAuthSessionRepository _sessions
        -IJwtTokenService _jwt
        -IRefreshTokenGenerator _generator
        -TimeProvider _clock
        -AuthSessionOptions _options
        +CreateAsync(User, method) SessionResult
        +RotateAsync(User, session, previous) SessionResult
    }

    %% ===== APPLICATION SERVICES =====
    class SemanticProfileDetector {
        +Detect(prompt) SemanticProfileDetectionResult
    }

    class VehicleSearchCriteriaMerger {
        +Merge(criteria, profiles, taxonomy) VehicleSearchCriteria
    }

    class VehicleSearchUrlBuilder {
        +Build(criteria, taxonomy) string
    }

    class VehicleCatalogSearchCriteriaNormalizer {
        +Normalize(request) NormalizedVehicleCatalogSearchCriteria
    }

    class VehicleSearchCriteriaCanonicalizer {
        +Canonicalize(criteria, taxonomy) VehicleSearchCriteria
    }

    class CatalogSyncValidator {
        +ValidateAndNormalize(source) CatalogItemValidationResult
        +ValidateSnapshot(validCount, previousValid) string
    }

    class StaticVehicleSearchTaxonomyProvider {
        +GetAsync() VehicleSearchTaxonomy
    }

    %% ===== INFRASTRUCTURE SERVICES =====
    class AiPromptInterpreter {
        -HttpClient _httpClient
        -OpenAiVehicleSearchCriteriaMapper _mapper
        +InterpretAsync(prompt, taxonomy) VehicleSearchCriteria
    }

    class OpenAiVehicleSearchCriteriaMapper {
        -VehicleSearchCriteriaCanonicalizer _canonicalizer
        +Map(contract, taxonomy) VehicleSearchCriteria
    }

    class PostgresCatalogPublisher {
        -BuscarroDbContext _dbContext
        -IUnitOfWork _unitOfWork
        +PublishAsync(generationId, timestamp) CatalogPublication
        +RollbackAsync(provider, targetId, timestamp) CatalogRollbackResult
    }

    class CarzinCatalogSource {
        -HttpClient _client
        -CarzinCircuitBreaker _breaker
        -TimeProvider _timeProvider
        +ReadPageAsync(page, pageSize) CatalogSourcePage
        Provider = "Carzin"
    }

    class PostgresVehicleCatalogReadService {
        +SearchAsync(criteria) VehicleCatalogSearchResult
    }

    class PostgresActiveVehicleCatalogReadService {
        +FindByProviderAndExternalIdAsync(provider, externalId) Vehicle
    }

    class PostgresGeneralVehicleCatalogReadService {
        +ListCountriesAsync() List~string~
        +ListStatesAsync(countries) List~string~
        +ListCitiesAsync(countries, states) List~string~
        +ListManufacturersAsync() List~string~
    }

    class CatalogQueryCache {
    }

    %% ===== INTERFACES (Domain Layer) =====
    class IUserRepository {
        <<interface>>
        +GetByIdAsync(Guid) User
        +GetByEmailAsync(string) User
        +ExistsByEmailAsync(string) bool
        +AddAsync(User)
    }

    class IFavoriteVehicleRepository {
        <<interface>>
        +ListByUserIdAsync(Guid) FavoriteVehicle[]
        +GetByIdAndUserIdAsync(Guid, Guid) FavoriteVehicle
        +ExistsAsync(Guid, string, string) bool
        +AddAsync(FavoriteVehicle)
        +Remove(FavoriteVehicle)
    }

    class IAuthSessionRepository {
        <<interface>>
        +LockUserAsync(Guid) User
        +LockSessionAsync(Guid) UserSession
        +LockIdentityAsync(string)
        +GetSessionAsync(Guid) UserSession
        +FindRefreshAsync(string) RefreshToken
        +AddSessionAsync(UserSession, RefreshToken)
        +RevokeSessionsAsync(Guid, Guid, DateTime, string)
        +RevokeRefreshTokensAsync(Guid, DateTime)
        +FindExternalLoginAsync(string, string) UserExternalLogin
        +AddExternalLoginAsync(UserExternalLogin)
        +AddChallengeAsync(GoogleAuthChallenge)
        +LockChallengeAsync(Guid) GoogleAuthChallenge
        +CleanupAsync(DateTime)
    }

    class ICatalogGenerationRepository {
        <<interface>>
        +AddAsync(CatalogGeneration)
        +GetByIdAsync(int) CatalogGeneration
        +GetCurrentByProviderAsync(string) CatalogGeneration
        +ListLoadingBeforeAsync(DateTimeOffset) CatalogGeneration[]
    }

    class IUnitOfWork {
        <<interface>>
        +SaveChangesAsync(CancellationToken) int
        +ExecuteInTransactionAsync(Func, CancellationToken)
    }

    %% ===== INFRASTRUCTURE INTERFACES (Application Layer) =====
    class IVehicleCatalogSource {
        <<interface>>
        +Provider string
        +PageSize int?
        +ReadPageAsync(int, int) CatalogSourcePage
    }

    class IVehicleCatalogItemNormalizer {
        <<interface>>
        +Provider string
        +PrepareAsync(CancellationToken)
        +Normalize(CatalogSourceVehicle) CatalogItemNormalizationResult
    }

    class IPasswordHasherService {
        <<interface>>
        +HashPassword(User, string) string
        +VerifyPassword(User, string) bool
    }

    class IJwtTokenService {
        <<interface>>
        +GenerateAccessToken(User, UserSession) string
    }

    class ICurrentUserService {
        <<interface>>
        +UserId Guid?
    }

    class IRefreshTokenGenerator {
        <<interface>>
        +Generate() (string token, string hash)
        +Hash(string) string
    }

    class ISessionIssuer {
        <<interface>>
        +CreateAsync(User, string) SessionResult
        +RotateAsync(User, UserSession, RefreshToken) SessionResult
    }

    class IGoogleTokenValidator {
        <<interface>>
        +ValidateAsync(string idToken) GoogleIdentity
    }

    class IAiPromptInterpreter {
        <<interface>>
        +InterpretAsync(string, VehicleSearchTaxonomy) VehicleSearchCriteria
    }

    class ICatalogPublisher {
        <<interface>>
        +PublishAsync(int, DateTimeOffset) CatalogPublication
        +RollbackAsync(string, int, DateTimeOffset) CatalogRollbackResult
    }

    class IVehicleSearchReadService {
        <<interface>>
        +SearchAsync(NormalizedVehicleCatalogSearchCriteria) VehicleCatalogSearchResult
    }

    class IActiveVehicleCatalogReadService {
        <<interface>>
        +FindByProviderAndExternalIdAsync(string, string) Vehicle
    }

    class IGeneralVehicleCatalogReadService {
        <<interface>>
        +ListCountriesAsync() List~string~
        +ListManufacturersAsync() List~string~
        +ListModelsAsync(string) List~string~
    }

    %% ===== RELATIONSHIPS =====
    VehiclesController --> FindAllVehiclesQuery : envia
    AiSearchController --> AiSearchQuery : envia
    AuthController --> RegisterUserCommand : envia
    AuthController --> LoginUserCommand : envia
    AuthController --> GoogleLoginCommand : envia
    GeneralController --> ListCountriesQuery : envia

    FindAllVehiclesHandler --> IVehicleSearchReadService : usa
    AiSearchHandler --> IAiPromptInterpreter : usa
    AiSearchHandler --> ISemanticProfileDetector : usa
    AiSearchHandler --> IVehicleSearchTaxonomyProvider : usa

    RegisterUserHandler --> IUserRepository : usa
    RegisterUserHandler --> IAuthSessionRepository : usa
    RegisterUserHandler --> IPasswordHasherService : usa
    RegisterUserHandler --> ISessionIssuer : usa
    RegisterUserHandler --> IUnitOfWork : usa

    LoginUserHandler --> IUserRepository : usa
    LoginUserHandler --> IPasswordHasherService : usa
    LoginUserHandler --> ISessionIssuer : usa

    GoogleLoginHandler --> IGoogleTokenValidator : usa
    GoogleLoginHandler --> ISessionIssuer : usa
    GoogleLoginHandler --> IPasswordHasherService : usa

    AddFavoriteVehicleHandler --> ICurrentUserService : usa
    AddFavoriteVehicleHandler --> IFavoriteVehicleRepository : usa
    AddFavoriteVehicleHandler --> IActiveVehicleCatalogReadService : usa

    SynchronizeProviderCatalogHandler --> IVehicleCatalogSource : itera
    SynchronizeProviderCatalogHandler --> IVehicleCatalogItemNormalizer : itera
    SynchronizeProviderCatalogHandler --> ICatalogPublisher : usa
    SynchronizeProviderCatalogHandler --> ICatalogGenerationRepository : usa

    AiPromptInterpreter ..|> IAiPromptInterpreter : implementa
    CarzinCatalogSource ..|> IVehicleCatalogSource : implementa
    PostgresCatalogPublisher ..|> ICatalogPublisher : implementa
    SessionIssuer ..|> ISessionIssuer : implementa
    PostgresVehicleCatalogReadService ..|> IVehicleSearchReadService : implementa
    PostgresActiveVehicleCatalogReadService ..|> IActiveVehicleCatalogReadService : implementa
    PostgresGeneralVehicleCatalogReadService ..|> IGeneralVehicleCatalogReadService : implementa
```

### 2.2 Diagrama de Estados - CatalogGeneration

```mermaid
stateDiagram-v2
    [*] --> Loading : "new CatalogGeneration(provider, createdAtUtc)"

    Loading --> Ready : MarkReady()
    Loading --> Failed : MarkFailed()

    Ready --> Current : "PublishAsync() → MarkCurrent()"

    Current --> Previous : "PublishAsync() → MarkPrevious()"

    Previous --> Current : "RollbackAsync() → RestoreAsCurrent()"
    Previous --> Ready : "MarkInactiveReady() (durante publish)"

    Failed --> [*] : "Cleanup catalog remove"
```

### 2.3 Fluxo de Sincronizacao de Catalogo

```
CatalogSynchronizationWorker (Buscarro.CatalogSync.Worker)
    │
    ├── Periodicamente verifica GetProviderSynchronizationDueQuery
    │
    ├── Envia SynchronizeProviderCatalogCommand(Provider)
    │     │
    │     ├── 1. Cria CatalogGeneration com status Loading
    │     ├── 2. IVehicleCatalogSource.ReadPageAsync() pagina por pagina
    │     │      ├── CarzinCatalogSource (API externa Carzin)
    │     │      └── AutoDevCatalogSource (API externa AutoDev)
    │     ├── 3. IVehicleCatalogItemNormalizer.Normalize() cada veiculo
    │     │      ├── CarzinVehicleCatalogItemNormalizer
    │     │      └── AutoDevVehicleCatalogItemNormalizer
    │     ├── 4. ICatalogSyncValidator.ValidateAndNormalize()
    │     ├── 5. IVehicleCatalogBatchWriter.WriteBatchAsync() em lotes
    │     ├── 6. Calcula checksum SHA-256 incremental
    │     ├── 7. generation.MarkReady() → status Ready
    │     └── 8. ICatalogPublisher.PublishAsync()
    │           ├── Adquire lock PostgreSQL (pg_advisory_xact_lock)
    │           ├── Transiciona geracao anterior: Current → Previous
    │           ├── Transiciona nova geracao: Ready → Current
    │           ├── Atualiza ProviderCatalogCurrent
    │           └── Cria CatalogPublication com totalizadores
    │
    └── CatalogCleanupWorker
          ├── Marca geracoes Loading abandonadas como Failed
          ├── Remove VehicleCatalogItem orfas
          └── Remove geracoes Failed/Ready antigas nao referenciadas
```

### 2.4 Fluxo de Busca com IA (AiSearch)

```
POST /api/aisearch { prompt: "Civic ate 50 mil" }
    │
    ▼
AiSearchHandler.Handle()
    │
    ├── 1. ISemanticProfileDetector.Detect(prompt)
    │      └── Extrai perfis semanticos (#economico, #familia, etc.)
    │
    ├── 2. IVehicleSearchTaxonomyProvider.GetAsync()
    │      └── Obtem taxonomia (cores, combustiveis, cambios canonicos)
    │
    ├── 3. IAiPromptInterpreter.InterpretAsync(sanitizedPrompt, taxonomy)
    │      ├── Envia prompt para OpenAI (gpt-4o-mini) com system prompt estruturado
    │      ├── OpenAI retorna JSON com structured output (json_schema)
    │      └── OpenAiVehicleSearchCriteriaMapper.Map() → VehicleSearchCriteria
    │
    ├── 4. VehicleSearchCriteriaMerger.Merge(explicitCriteria, profiles, taxonomy)
    │      └── Combina criterios explicitos da IA com perfis semanticos
    │
    └── 5. VehicleSearchUrlBuilder.Build(criteria, taxonomy)
           └── Retorna URL de busca para o frontend (AiSearchResponse.SearchUrl)
```

### 2.5 Estrutura em Camadas (Clean Architecture)

```
┌──────────────────────────────────────────────────────────────┐
│                      Buscarro.Api                            │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Controllers: Vehicles, Favorites, Auth, AiSearch,       │ │
│  │              General                                    │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Middlewares: ApiExceptionMiddleware                     │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Config: AuthTransport, ApiHostComposition, Cors,        │ │
│  │         Swagger, HealthChecks, JwtBearer                │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────────┬─────────────────────────────────┘
                             │ IMediator (MediatR)
┌────────────────────────────▼─────────────────────────────────┐
│                   Buscarro.Application                        │
│  ┌──────────────────────┐  ┌───────────────────────────────┐ │
│  │ Commands (13)        │  │ Handlers (27)                  │ │
│  │ Queries (14)         │  │ IRequestHandler<TCommand,     │ │
│  │ (CQRS contracts)     │  │   TResponse>                  │ │
│  └──────────────────────┘  └───────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ DTOs (33): VehicleCatalogSearchRequest, AiSearchRequest,│ │
│  │   SessionResult, AuthResponse, VehicleResponse, etc.    │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Interfaces (21): IVehicleSearchReadService,              │ │
│  │   IAiPromptInterpreter, ICatalogPublisher,              │ │
│  │   IVehicleCatalogSource, ISessionIssuer, etc.           │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Application Services: SemanticProfileDetector,          │ │
│  │   VehicleSearchCriteriaMerger, CatalogSyncValidator,    │ │
│  │   SessionIssuer, StaticVehicleSearchTaxonomyProvider    │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Exceptions (10): AuthFlowException, ConflictException,  │ │
│  │   NotFoundException, ValidationException, etc.          │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────────┬─────────────────────────────────┘
                             │ Interfaces
┌────────────────────────────▼─────────────────────────────────┐
│                  Buscarro.Infrastructure                      │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Persistence: BuscarroDbContext (EF Core + PostgreSQL),  │ │
│  │   12 EntityTypeConfigurations, 4 Migrations             │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Repositories (12): UserRepository,                      │ │
│  │   FavoriteVehicleRepository, AuthSessionRepository,     │ │
│  │   CatalogGenerationRepository, VehicleCatalogWriteRepo, │ │
│  │   PostgresVehicleCatalogReadService, etc.               │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Services (13): AiPromptInterpreter (OpenAI),            │ │
│  │   PostgresCatalogPublisher, PasswordHasherService,      │ │
│  │   GoogleTokenValidator, RefreshTokenGenerator,          │ │
│  │   CatalogQueryCache, PostgresCatalogReadinessProbe      │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Providers (4): CarzinCatalogSource,                     │ │
│  │   AutoDevCatalogSource, BcbPtaxExchangeRateProvider,     │ │
│  │   CarzinCircuitBreaker                                  │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ UnitOfWork: EfCoreUnitOfWork (transactional)            │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────────┬─────────────────────────────────┘
                             │ Domain interfaces
┌────────────────────────────▼─────────────────────────────────┐
│                     Buscarro.Domain                           │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Entities (14): User, UserSession, RefreshToken,         │ │
│  │   UserExternalLogin, GoogleAuthChallenge,               │ │
│  │   FavoriteVehicle, CatalogGeneration,                   │ │
│  │   VehicleCatalogItem, ProviderCatalogCurrent,           │ │
│  │   CatalogPublication, Vehicle, VehicleProviderManufact. │ │
│  │   VehicleProviderModel, VehicleProviderVersion          │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Enums (1): CatalogGenerationStatus                      │ │
│  │   (Loading, Ready, Current, Previous, Failed)           │ │
│  ├─────────────────────────────────────────────────────────┤ │
│  │ Repository Interfaces (9): IUserRepository,             │ │
│  │   IFavoriteVehicleRepository, IAuthSessionRepository,   │ │
│  │   ICatalogGenerationRepository, IUnitOfWork, etc.       │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

### 2.6 Padroes de Projeto Identificados

| Padrao | Onde e aplicado |
|--------|----------------|
| **CQRS** | Commands e Queries separados; Handlers dedicados via MediatR |
| **Repository** | Interfaces no Domain, implementacoes EF Core no Infrastructure |
| **Unit of Work** | `IUnitOfWork` com `ExecuteInTransactionAsync` para operacoes atomicas |
| **Strategy** | `IVehicleCatalogSource` com multiplas implementacoes (Carzin, AutoDev) |
| **Strategy** | `IVehicleCatalogItemNormalizer` com normalizadores por provider |
| **Circuit Breaker** | `CarzinCircuitBreaker` para chamadas HTTP a API externa |
| **State Machine** | `CatalogGeneration` com maquina de estados (Loading → Ready → Current → Previous) |
| **Mediator** | MediatR desacoplando Controllers de Handlers |
| **Dependency Injection** | Composicao completa em `ApiHostComposition.ConfigureServices()` |
| **Factory Method** | `IDbContextFactory<BuscarroDbContext>` para workers |
| **Decorator** | `CatalogQueryCache` envolvendo `IVehicleSearchReadService` |
| **Lock Pattern** | `pg_advisory_xact_lock` para publicacao atomica de catalogo |
| **Identity Map** | EF Core ChangeTracker como Identity Map no DbContext |
