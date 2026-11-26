# Graph Report - valores-acordados-seccion-437196  (2026-11-25)

## Corpus Check
- 270 files · ~77,792 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1631 nodes · 4107 edges · 134 communities (70 shown, 36 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 40 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `1df8b784`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- .http
- DocumentType
- IssueCertificate.php
- composer.json
- Illuminate\Database\Eloquent\Model
- Tenant
- SignatureSessionResource
- Province
- bootstrap.sh
- Illuminate\Contracts\Queue\ShouldQueue
- RequestSignature
- Illuminate\Database\Migrations\Migration
- CreateProviderSession
- scripts
- StoreSignatureSessionRequest.php
- TenantSuspensionTest
- MaskSensitiveData
- firma-hmac.js
- IssuanceLedgerTest
- DeliveryMode
- FirmaSeguraDriver.php
- TransactionalValidationStatus
- ProviderAccount
- .makeSignatureRequest
- Spatie\Enum\Laravel\Enum
- Integración del SaaS con el Signing Gateway
- RuntimeException
- ProductType
- RequestStatus
- RevocationStatus
- AuditLog
- RegularValidationStatus
- StoreSignatureSessionRequest
- ProviderRequestException
- SignatureRequest
- Provider
- Illuminate\Database\Seeder
- ProviderWebhookTest
- CertificateVaultEntry
- Illuminate\Support\Facades\Schema
- Illuminate\Database\Schema\Blueprint
- SessionRejectionCode
- TenantController.php
- Controller
- TestCase
- LogicException
- TransactionalValidationType
- LivenessTestController.php
- Signing Gateway — Arquitectura
- dev
- GatewayHealth
- Closure
- 13. F1 — Flujo Transaccional (FirmaSegura) en detalle
- 15. F1 — Tercero Vinculado (FirmaSegura) en detalle
- 16. Rediseño 2026-10-22 — F1 Flujo por API, colas, cifrado, UUID y autenticación
- RegularValidationErrorCode
- 14. Certificación FirmaSegura (correo de inicio de integración, 2026-10-18)
- RegularValidationType
- keywords
- scramble.php
- 7. Flujos clave
- liveness.jsx
- RegularSignatureFlowTest
- 3. Abstracción multi‑proveedor
- SessionErrorCode
- Illuminate\Database\Eloquent\Relations\BelongsTo
- EvidenceType
- .handle
- Illuminate\Http\JsonResponse
- Illuminate\Foundation\Testing\RefreshDatabase
- SignatureFlow
- api.php
- Illuminate\Http\Request
- Cambios en la plataforma (signature-saas) para el gateway endurecido
- require
- require-dev
- StrictIdentificationConfigTest
- SignatureSessionFlowTest
- setup
- Signing Gateway — Instalación del servidor
- config
- ApiClient
- RequestType
- psr-4
- UpdateTenantProductsRequest
- IssueApiClientCredentials
- SessionStep
- SessionReconciler
- Illuminate\Foundation\Http\FormRequest
- Signing Gateway
- ClientNotification
- CloudEventType
- IssuanceController.php
- KeyRing
- NetworkHardeningTest
- PlatformPairingTest
- PlatformTlsTrustTest
- SessionStage
- tls-rotate.sh
- SessionFailureCode
- Illuminate\Database\Eloquent\Concerns\HasUuids
- RegularRequestState
- 2. Configuración por cliente (admin del SaaS)
- LinkedPartnerStatus
- TermsType
- gw

## God Nodes (most connected - your core abstractions)
1. `SignatureRequest` - 150 edges
2. `RequestStatus` - 113 edges
3. `Tenant` - 84 edges
4. `AuditLog` - 75 edges
5. `ProviderAccount` - 70 edges
6. `ApiClient` - 68 edges
7. `ProductType` - 64 edges
8. `Controller` - 55 edges
9. `TestCase` - 55 edges
10. `SignatureFlow` - 53 edges

## Surprising Connections (you probably didn't know these)
- `ClientNotificationDeliveryTest` --references--> `ApiClient`  [EXTRACTED]
  tests/Feature/ClientNotificationDeliveryTest.php → app/Models/ApiClient.php
- `IssuanceLedgerTest` --references--> `ProviderAccount`  [EXTRACTED]
  tests/Feature/IssuanceLedgerTest.php → app/Models/ProviderAccount.php
- `ProviderWebhookTest` --references--> `ProviderAccount`  [EXTRACTED]
  tests/Feature/ProviderWebhookTest.php → app/Models/ProviderAccount.php
- `SessionReconciliationTest` --references--> `ProviderAccount`  [EXTRACTED]
  tests/Feature/SessionReconciliationTest.php → app/Models/ProviderAccount.php
- `TenantSuspensionTest` --references--> `ProviderAccount`  [EXTRACTED]
  tests/Feature/TenantSuspensionTest.php → app/Models/ProviderAccount.php

## Import Cycles
- None detected.

## Communities (134 total, 36 thin omitted)

### Community 0 - ".http"
Cohesion: 0.18
Nodes (4): FirmaSeguraDriver, static, Illuminate\Http\Client\PendingRequest, Illuminate\Http\Client\Response

### Community 1 - "DocumentType"
Cohesion: 0.17
Nodes (4): DocumentType, StoreRegularCorrectionRequest, self, ValidDocument

### Community 2 - "IssueCertificate.php"
Cohesion: 0.20
Nodes (5): IssueCertificate, Illuminate\Queue\Attributes\FailOnTimeout, Illuminate\Queue\Attributes\Timeout, Illuminate\Queue\Middleware\Skip, Illuminate\Queue\Middleware\WithoutOverlapping

### Community 3 - "composer.json"
Cohesion: 0.14
Nodes (13): autoload-dev, psr-4, description, extra, laravel, dont-discover, license, minimum-stability (+5 more)

### Community 4 - "Illuminate\Database\Eloquent\Model"
Cohesion: 0.17
Nodes (7): VaultEncrypted, SignatureRequestTransition, TermsAcceptance, Illuminate\Contracts\Database\Eloquent\CastsAttributes, Illuminate\Database\Eloquent\Attributes\Fillable, Illuminate\Database\Eloquent\Attributes\Hidden, Illuminate\Database\Eloquent\Model

### Community 5 - "Tenant"
Cohesion: 0.06
Nodes (12): LimitExceeded, EmissionHaltedException, LimitExceededException, Tenant, UsageGuard, DateTimeInterface, Exception, Illuminate\Database\Eloquent\Relations\HasMany (+4 more)

### Community 6 - "SignatureSessionResource"
Cohesion: 0.12
Nodes (10): LivenessResultController, LivenessSessionController, RegularCorrectionController, SignatureSessionCancellationController, SignatureSessionController, SignatureSessionRefreshController, SignatureSessionResource, Illuminate\Http\Resources\Json\AnonymousResourceCollection (+2 more)

### Community 7 - "Province"
Cohesion: 0.21
Nodes (6): City, Province, CityFactory, ProvinceFactory, Illuminate\Database\Eloquent\Factories\Factory, Illuminate\Database\Eloquent\Factories\HasFactory

### Community 8 - "bootstrap.sh"
Cohesion: 0.28
Nodes (22): artisan(), as_app(), ask(), configure(), fail(), fcontext(), info(), install_app() (+14 more)

### Community 9 - "Illuminate\Contracts\Queue\ShouldQueue"
Cohesion: 0.24
Nodes (13): CancelOpenRequests, HandlesProviderSession, QueueHeartbeat, RequestLivenessSession, SubmitFaceLiveness, SubmitRegularRequest, ValidateCivilRegistry, Illuminate\Contracts\Queue\ShouldBeEncrypted (+5 more)

### Community 10 - "RequestSignature"
Cohesion: 0.05
Nodes (17): ApiDocsServiceProvider, AppServiceProvider, RequestSignature, Dedoc\Scramble\Scramble, Dedoc\Scramble\Support\Generator\OpenApi, Dedoc\Scramble\Support\Generator\Operation, Dedoc\Scramble\Support\Generator\Parameter, Dedoc\Scramble\Support\Generator\Response (+9 more)

### Community 12 - "CreateProviderSession"
Cohesion: 0.18
Nodes (7): CreateProviderSession, Illuminate\Cache\RateLimiting\Limit, Illuminate\Cookie\Middleware\EncryptCookies, Illuminate\Foundation\Http\Middleware\ValidateCsrfToken, Laravel\Sanctum\Http\Middleware\AuthenticateSession, Laravel\Sanctum\Sanctum, ApiFlowJobsTest

### Community 13 - "scripts"
Cohesion: 0.13
Nodes (15): scripts, post-autoload-dump, post-create-project-cmd, post-update-cmd, pre-package-uninstall, test, Illuminate\\Foundation\\ComposerScripts::postAutoloadDump, Illuminate\\Foundation\\ComposerScripts::prePackageUninstall (+7 more)

### Community 14 - "StoreSignatureSessionRequest.php"
Cohesion: 0.26
Nodes (5): EcuadorianIdentification, EcuadorianRuc, Illuminate\Contracts\Validation\ValidationRule, Illuminate\Translation\PotentiallyTranslatedString, Spatie\Enum\Laravel\Rules\EnumRule

### Community 16 - "MaskSensitiveData"
Cohesion: 0.23
Nodes (7): MaskSensitiveData, Illuminate\Log\Logger, Monolog\Handler\NullHandler, Monolog\Handler\StreamHandler, Monolog\Handler\SyslogUdpHandler, Monolog\LogRecord, Monolog\Processor\PsrLogMessageProcessor

### Community 17 - "firma-hmac.js"
Cohesion: 0.20
Nodes (9): canonical, CryptoJS, nonce, secret, separator, signature, timestamp, token (+1 more)

### Community 20 - "FirmaSeguraDriver.php"
Cohesion: 0.10
Nodes (7): DrivesApiFlow, CertificateData, CivilRegistryResult, LivenessCredentials, LivenessResult, SessionData, Carbon\CarbonImmutable

### Community 22 - "ProviderAccount"
Cohesion: 0.10
Nodes (4): ProviderAccount, FakesFirmaSegura, GatewayHealthTest, TenantProductsTest

### Community 24 - "Spatie\Enum\Laravel\Enum"
Cohesion: 0.12
Nodes (4): AutoCancellationReason, LinkedPartnerCertificateType, TransactionalRequestStatus, Spatie\Enum\Laravel\Enum

### Community 25 - "Integración del SaaS con el Signing Gateway"
Cohesion: 0.14
Nodes (14): 10. Firmas Regulares (REGULAR), 11. Notificaciones del gateway hacia el SaaS, 12. Consideraciones técnicas para el SaaS, 13. Checklist de implementación, 1. Qué es el gateway y qué NO debe hacer el SaaS, 3. Autenticación de cada petición al gateway, 4. Elegir el flujo según las condiciones comerciales, 5. Catálogos (+6 more)

### Community 26 - "RuntimeException"
Cohesion: 0.29
Nodes (3): TrackingBudgetExhaustedException, Illuminate\Foundation\Testing\Attributes\Seed, RuntimeException

### Community 27 - "ProductType"
Cohesion: 0.07
Nodes (16): CreateSignatureSession, Environment, ProductType, NoProviderAvailableException, BlindIndex, TermsCatalog, static, SignatureProvider (+8 more)

### Community 28 - "RequestStatus"
Cohesion: 0.17
Nodes (3): self, RequestStatus, SessionReconciliationTest

### Community 30 - "AuditLog"
Cohesion: 0.05
Nodes (26): PairPlatform, RevokeApiClient, SuspendTenant, BackfillIssuanceLedger, CreateApiClient, CreateTenant, GenerateGatewayKeys, HaltEmission (+18 more)

### Community 33 - "ProviderRequestException"
Cohesion: 0.12
Nodes (4): CancelSignatureSession, self, ProviderRequestException, StopWhenEmissionBlocked

### Community 34 - "SignatureRequest"
Cohesion: 0.12
Nodes (5): SignatureRequest, SignatureRequestPolicy, Illuminate\Auth\Access\Response, Illuminate\Contracts\View\View, Illuminate\Database\Eloquent\Relations\HasOne

### Community 36 - "Illuminate\Database\Seeder"
Cohesion: 0.43
Nodes (4): DatabaseSeeder, ProvinceSeeder, Illuminate\Database\Console\Seeds\WithoutModelEvents, Illuminate\Database\Seeder

### Community 38 - "CertificateVaultEntry"
Cohesion: 0.13
Nodes (6): CertificateVaultEntry, SignatureDocument, Illuminate\Database\Eloquent\Builder, Illuminate\Database\Eloquent\Prunable, Illuminate\Support\Facades\Schedule, Illuminate\Support\Facades\Storage

### Community 53 - "Controller"
Cohesion: 0.11
Nodes (12): ProductController, CatalogController, CertificateController, PairingController, PingController, HealthController, ProductController, TlsController (+4 more)

### Community 54 - "TestCase"
Cohesion: 0.15
Nodes (5): Illuminate\Foundation\Testing\TestCase, DevToolsExposureTest, EnvironmentIsolationTest, GatewayDoctorTest, TestCase

### Community 55 - "LogicException"
Cohesion: 0.14
Nodes (5): InvalidStatusTransition, self, self, TermsData, LogicException

### Community 57 - "LivenessTestController.php"
Cohesion: 0.20
Nodes (4): ProviderEventController, LivenessTestController, Illuminate\Support\Facades\Cache, Illuminate\Support\Facades\Route

### Community 58 - "Signing Gateway — Arquitectura"
Cohesion: 0.12
Nodes (16): 10. Escalabilidad, 11. Plan por fases, 12. Pendientes, 17. Endurecimiento 2026-11-02 — gateway cerrado y control de afiliados, 18. Instalación y emparejamiento 2026-11-02, 19. Monitor de salud 2026-11-03, 1. Decisiones base, 20. Red privada, certificado por emparejamiento y puesta en marcha 2026-11-05 (+8 more)

### Community 59 - "dev"
Cohesion: 0.67
Nodes (3): dev, Composer\\Config::disableProcessTimeout, @php artisan dev

### Community 62 - "GatewayHealth"
Cohesion: 0.07
Nodes (12): RecordProviderCall, Heartbeat, TlsTrust, TrackingBudget, EmissionGuard, GatewayHealth, Carbon\CarbonInterface, Illuminate\Http\Client\Events\ConnectionFailed (+4 more)

### Community 63 - "Closure"
Cohesion: 0.14
Nodes (14): AssignRequestContext, EnsureActiveApiClient, RestrictSourceNetwork, VerifyRequestSignature, Closure, Illuminate\Foundation\Application, Illuminate\Foundation\Configuration\Exceptions, Illuminate\Foundation\Configuration\Middleware (+6 more)

### Community 64 - "13. F1 — Flujo Transaccional (FirmaSegura) en detalle"
Cohesion: 0.22
Nodes (9): 13.1 Endpoints del proveedor, 13.2 Datos de entrada (FormRequest `StoreTransactionalRequest`), 13.3 Mapeo de estados, 13.4 Secuencia, 13.5 Respaldo si no llega el webhook `GENERATED`, 13.6 Tareas F0 (base), 13.7 Tareas F1 (transaccional), 13.8 Preguntas específicas de F1 para FirmaSegura (+1 more)

### Community 65 - "15. F1 — Tercero Vinculado (FirmaSegura) en detalle"
Cohesion: 0.22
Nodes (9): 15.1 Qué cambia con este flujo, 15.2 Endpoints, 15.3 Tipos de certificado, 15.4 Mapeo de estados, 15.5 Paquete de evidencias, 15.6 Verificación de identidad (lo que el aliado debe hacer), 15.7 Bloqueantes a resolver con FirmaSegura, 15.8 Tareas F1 (Tercero Vinculado) (+1 more)

### Community 66 - "16. Rediseño 2026-10-22 — F1 Flujo por API, colas, cifrado, UUID y autenticación"
Cohesion: 0.18
Nodes (11): 16.1 El Flujo por API de FirmaSegura, 16.2 Diseño asíncrono (colas), 16.3 Catálogos como enums (spatie/laravel-enum), 16.4 UUID en todos los modelos, 16.5 Protección de firmas, contraseñas y datos personales, 16.6 Autenticación SaaS → gateway (token configurado en el admin del SaaS), 16.7.1 Reconciliación de estados (implementada 2026-10-23), 16.7.2 Firmas Regulares y elección de flujo por condiciones comerciales (2026-10-23) (+3 more)

### Community 69 - "14. Certificación FirmaSegura (correo de inicio de integración, 2026-10-18)"
Cohesion: 0.29
Nodes (7): 14.1 Lo que pide FirmaSegura, 14.2 Checklist → dónde se cumple, 14.3 Reglas condicionales (flujo Regular, `POST /collector/request`), 14.4 Presupuesto de consultas de estado, 14.5 Datos de prueba en el proyecto, 14.6 Impacto en las fases, 14. Certificación FirmaSegura (correo de inicio de integración, 2026-10-18)

### Community 71 - "keywords"
Cohesion: 0.67
Nodes (3): keywords, framework, laravel

### Community 75 - "7. Flujos clave"
Cohesion: 0.40
Nodes (5): 7.1 Alta de solicitud (SaaS → gateway → proveedor), 7.2 Webhook con certificado (crítico: entrega de una sola vez), 7.3 Entrega del certificado, 7.4 Conciliación (scheduler), 7. Flujos clave

### Community 76 - "liveness.jsx"
Cohesion: 0.38
Nodes (6): displayText, LivenessTest(), complete(), start(), postJson(), root

### Community 79 - "3. Abstracción multi‑proveedor"
Cohesion: 0.50
Nodes (4): 3.1 Productos internos (independientes del proveedor), 3.2 Contratos por capacidad, 3.3 Resolución de drivers, 3. Abstracción multi‑proveedor

### Community 86 - "Illuminate\Database\Eloquent\Relations\BelongsTo"
Cohesion: 0.10
Nodes (4): IssuanceLedgerEntry, TenantProduct, IssuanceLedger, Illuminate\Database\Eloquent\Relations\BelongsTo

### Community 89 - "Illuminate\Http\JsonResponse"
Cohesion: 0.21
Nodes (5): ClientController, TenantProductController, TenantStatusController, Dedoc\Scramble\Attributes\HeaderParameter, Illuminate\Http\JsonResponse

### Community 91 - "Illuminate\Foundation\Testing\RefreshDatabase"
Cohesion: 0.15
Nodes (8): Illuminate\Foundation\Testing\RefreshDatabase, Illuminate\Http\Client\Request, Illuminate\Http\Client\RequestException, Illuminate\Support\Facades\Bus, Illuminate\Support\Facades\Http, InteractsWithSignedApi, LocationCatalogTest, PlatformCredentialTest

### Community 92 - "SignatureFlow"
Cohesion: 0.11
Nodes (9): ApplicationType, CertificatePeriod, SignatureFlow, self, ProductOffering, FirmaSeguraOfferings, Illuminate\Contracts\Encryption\DecryptException, Illuminate\Support\Facades\Event (+1 more)

### Community 93 - "api.php"
Cohesion: 0.26
Nodes (3): PermissionName, PlatformCredentialController, LivenessCredentialController

### Community 95 - "Illuminate\Http\Request"
Cohesion: 0.16
Nodes (7): IssuanceController, ProductController, CityResource, IssuanceLedgerEntryResource, ProvinceResource, Illuminate\Http\Request, Illuminate\Http\Resources\Json\JsonResource

### Community 97 - "Cambios en la plataforma (signature-saas) para el gateway endurecido"
Cohesion: 0.11
Nodes (18): 0. Requisito de red (antes de todo), 1.1 Certificado de la API: viaja con el emparejamiento, 1. Ficha del proveedor: URL y código de emparejamiento, 2. Catálogo con la credencial de servicio, 3. Reenvío de los avisos del proveedor (nuevo), 4. Una sola URL de notificaciones (dominio central), 5. Alta de afiliados sin credenciales huérfanas, 6. Suspender y bloquear afiliados (+10 more)

### Community 98 - "require"
Cohesion: 0.22
Nodes (9): require, dedoc/scramble, laravel/framework, laravel/sanctum, laravel/tinker, php, spatie/laravel-enum, spatie/laravel-permission (+1 more)

### Community 99 - "require-dev"
Cohesion: 0.20
Nodes (10): require-dev, brianium/paratest, fakerphp/faker, laravel/boost, laravel/pail, laravel/pao, laravel/pint, mockery/mockery (+2 more)

### Community 100 - "StrictIdentificationConfigTest"
Cohesion: 0.19
Nodes (4): PHPUnit\Framework\Attributes\DataProvider, PHPUnit\Framework\TestCase, StrictIdentificationConfigTest, EcuadorianIdentificationTest

### Community 102 - "setup"
Cohesion: 0.25
Nodes (8): post-root-package-install, setup, composer install, npm install --ignore-scripts, npm run build, @php artisan key:generate, @php artisan migrate --force, @php -r \"file_exists('.env') || copy('.env.example', '.env');\

### Community 103 - "Signing Gateway — Instalación del servidor"
Cohesion: 0.08
Nodes (23): 0. Datos de la instalación, A1. Red privada en Proxmox (VNet), A2. IP privada en Plesk (VM 100), A3. AlmaLinux 9 en el gateway (VM 102), A. Prerrequisitos (una vez, a mano), Administración diaria: `gw`, B1. Llevar el script al servidor, B2. Ejecutarlo (+15 more)

### Community 104 - "config"
Cohesion: 0.29
Nodes (7): pestphp/pest-plugin, php-http/discovery, config, allow-plugins, optimize-autoloader, preferred-install, sort-packages

### Community 106 - "ApiClient"
Cohesion: 0.10
Nodes (9): ApiClient, User, static, UserFactory, Illuminate\Foundation\Auth\User, Illuminate\Notifications\Notifiable, Illuminate\Support\Facades\Hash, Laravel\Sanctum\HasApiTokens (+1 more)

### Community 108 - "psr-4"
Cohesion: 0.40
Nodes (5): autoload, psr-4, App\\, Database\\Factories\\, Database\\Seeders\\

### Community 116 - "IssueApiClientCredentials"
Cohesion: 0.15
Nodes (7): IssueApiClientCredentials, SealedBox, Illuminate\Database\QueryException, Illuminate\Support\Facades\DB, Illuminate\Support\Str, InvalidArgumentException, Pdo\Mysql

### Community 117 - "SessionStep"
Cohesion: 0.13
Nodes (4): ReconcileSignatureSessions, SessionStep, ReconcileSignatureSession, NextAction

### Community 118 - "SessionReconciler"
Cohesion: 0.15
Nodes (4): SessionReconciler, SessionTracking, RegularRequestStatus, SessionStatus

### Community 122 - "Illuminate\Foundation\Http\FormRequest"
Cohesion: 0.19
Nodes (4): StoreApiClientRequest, StoreLivenessResultRequest, NotificationTarget, Illuminate\Foundation\Http\FormRequest

### Community 123 - "Signing Gateway"
Cohesion: 0.17
Nodes (9): Catálogos, Clientes del SaaS, Documentación y pruebas en Apidog, Grafo de conocimiento (graphify), Producción, Pruebas, Puesta en marcha (desarrollo), Signing Gateway (+1 more)

### Community 124 - "ClientNotification"
Cohesion: 0.21
Nodes (5): DeliverClientNotification, ClientNotification, self, Illuminate\Contracts\Queue\ShouldBeUnique, ClientNotificationDeliveryTest

### Community 126 - "IssuanceController.php"
Cohesion: 0.20
Nodes (6): ProvinceCityController, ProvinceController, TermsController, Dedoc\Scramble\Attributes\QueryParameter, Spatie\QueryBuilder\AllowedFilter, Spatie\QueryBuilder\QueryBuilder

### Community 130 - "KeyRing"
Cohesion: 0.33
Nodes (3): KeyRing, Encrypter, Illuminate\Encryption\Encrypter

### Community 137 - "tls-rotate.sh"
Cohesion: 0.48
Nodes (5): expires_within_days(), generate(), next_acknowledged(), reload_nginx(), tls-rotate.sh script

### Community 142 - "Illuminate\Database\Eloquent\Concerns\HasUuids"
Cohesion: 0.12
Nodes (12): RoleName, Permission, PersonalAccessToken, Role, RolesAndPermissionsSeeder, Illuminate\Database\Eloquent\Concerns\HasUuids, Illuminate\Database\Migrations\Migrator, Laravel\Sanctum\PersonalAccessToken (+4 more)

### Community 147 - "2. Configuración por cliente (admin del SaaS)"
Cohesion: 0.40
Nodes (5): 2. Configuración por cliente (admin del SaaS), Alta automática desde el backoffice del SaaS, Credencial de servicio y reenvío de avisos del proveedor, Instalación y emparejamiento, Registro de emisiones (para facturar y conciliar)

## Knowledge Gaps
- **173 isolated node(s):** `$schema`, `name`, `type`, `description`, `laravel` (+168 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 522 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **36 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SignatureRequest` connect `SignatureRequest` to `.http`, `DocumentType`, `IssueCertificate.php`, `Illuminate\Database\Eloquent\Model`, `Tenant`, `SignatureSessionResource`, `Illuminate\Contracts\Queue\ShouldQueue`, `CreateProviderSession`, `Illuminate\Database\Eloquent\Concerns\HasUuids`, `TenantSuspensionTest`, `RegularRequestState`, `IssuanceLedgerTest`, `FirmaSeguraDriver.php`, `ProviderAccount`, `.makeSignatureRequest`, `ProductType`, `RequestStatus`, `AuditLog`, `ProviderRequestException`, `ProviderWebhookTest`, `Controller`, `LogicException`, `LivenessTestController.php`, `GatewayHealth`, `RegularSignatureFlowTest`, `Illuminate\Database\Eloquent\Relations\BelongsTo`, `Illuminate\Foundation\Testing\RefreshDatabase`, `SignatureFlow`, `api.php`, `Illuminate\Http\Request`, `SignatureSessionFlowTest`, `IssueApiClientCredentials`, `SessionStep`, `SessionReconciler`, `ClientNotification`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Why does `RequestStatus` connect `RequestStatus` to `IssueCertificate.php`, `Tenant`, `SignatureSessionResource`, `Illuminate\Contracts\Queue\ShouldQueue`, `CreateProviderSession`, `TenantSuspensionTest`, `IssuanceLedgerTest`, `.makeSignatureRequest`, `Spatie\Enum\Laravel\Enum`, `ProductType`, `AuditLog`, `ProviderRequestException`, `SignatureRequest`, `ProviderWebhookTest`, `Controller`, `LogicException`, `LivenessTestController.php`, `Illuminate\Database\Eloquent\Relations\BelongsTo`, `Illuminate\Foundation\Testing\RefreshDatabase`, `SignatureFlow`, `SignatureSessionFlowTest`, `IssueApiClientCredentials`, `SessionStep`, `SessionReconciler`?**
  _High betweenness centrality (0.058) - this node is a cross-community bridge._
- **Why does `ProviderAccount` connect `ProviderAccount` to `.http`, `Illuminate\Database\Eloquent\Model`, `PlatformPairingTest`, `Tenant`, `Illuminate\Database\Eloquent\Concerns\HasUuids`, `TenantSuspensionTest`, `RegularRequestState`, `IssuanceLedgerTest`, `FirmaSeguraDriver.php`, `.makeSignatureRequest`, `ProductType`, `RequestStatus`, `AuditLog`, `ProviderWebhookTest`, `LogicException`, `LivenessTestController.php`, `GatewayHealth`, `.handle`, `Illuminate\Foundation\Testing\RefreshDatabase`, `SignatureFlow`, `IssueApiClientCredentials`, `SessionStep`?**
  _High betweenness centrality (0.055) - this node is a cross-community bridge._
- **What connects `$schema`, `name`, `type` to the rest of the system?**
  _173 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `composer.json` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `Tenant` be split into smaller, more focused modules?**
  _Cohesion score 0.05928614640048397 - nodes in this community are weakly interconnected._
- **Should `SignatureSessionResource` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._