# Requisitos Técnicos para hospedagem, operação e disponibilização de sistemas Web na infraestrutura da Diretoria de Tecnologia da Informação

Status: Em andamento
Data: 3 de dezembro de 2026 08:52

<aside>

### Arquitetura de Contêineres e Infraestrutura (Docker & Kubernetes)

Padronização do empacotamento da aplicação, portabilidade, isolamento de build e execução segura sem privilégios de administrador (*root*).

<aside>

- **Seção 3 (Requisitos Gerais):** Define a obrigatoriedade de compatibilidade com o ambiente de contêineres;
- **Seção 4.1 (Execução da aplicação):** Exige o fornecimento da aplicação em imagem versionada e isolada;
- **Seção 8 (Segurança dos Contêineres)**: Proibição de execução como root (execução não-root) e remoção de *capabilities.*
</aside>

#### **Build em múltiplos estágios (Multi-Stage Build)**

**Requisito:** no `Dockerfile`, presença de blocos como `FROM node:22-alpine AS builder` (para compilação) e `FROM node:22-alpine AS runner` (para cópia exclusiva do binário gerado), eliminando compiladores na imagem final.

```tsx
// frontend/Dockerfile
FROM node:22-alpine
```

```tsx
// backend/Dockerfile
FROM node:22-alpine
```

#### **Usuário sem privilégios**

**Requisito:** instruções como `USER node` ou `USER nginx` garantindo que o contêiner não rode como root.

```docker
# docker-compose.yml
services:
# 2. Backend (NestJS + TypeScript)
  backend:
	  environment: 
	      DB_USER: ${MariaDB_USER:-root}
```

#### **Orquestração**

**Requisito:** no `docker-compose.yml`, mapeamento de portas altas (ex.: `8080:8080`) e variáveis de ambiente sem montagens indevidas de diretórios do sistema host.

```docker
# docker-compose.yml
services:
  # 1. Banco de Dados MariaDB
  database:
      ports:
      - ${DB_PORT:-3306}:3306
      
  # 2. Backend (NestJS + TypeScript)
  backend:
      ports:
      - ${API_PORT:-3000}:3000
      environment:
		    ports:
		      DB_PORT: 3306
  
  # 3. Frontend (React + SCSS)
  frontend:
      ports:
	      - ${FRONTEND_PORT:-5173}:5173
      environment:
	      - VITE_API_URL=http://localhost:${API_PORT:-3000}

```

</aside>

<aside>

### **Monitoramento, Saúde e Alta Disponibilidade (Health Checks** **&** **Stateless)**

Observabilidade, capacidade de autorrecuperação pelo Kubernetes (*liveness/readiness probes*) e suporte a execução distribuída.

<aside>

- **Seção 4.1 (Execução da aplicação - item 5):** Exige obrigatoriamente a implementação de interface de *health check* para verificação de saúde da aplicação;
- **Seção 4.3 (Alta disponibilidade):** Determina que a aplicação não dependa de estado no *filesystem* local (*stateless*), suporte execução em réplicas distribuídas e utilize gerenciamento externo de sessões;
- **Seção 11 (Monitoramento):** Exige a exposição de métricas de disponibilidade, erros HTTP, latência e compatibilidade com o software Prometheus.
</aside>

#### **Endpoint de Saúde**

**Requisito:** em `app.controller.ts`, rota GET dedicada (ex.: `@Get('/api/saude')` ou `@Get('/health')`) que realiza uma verificação ativa no banco de dados (ex.: `SELECT 1`) e retorna HTTP 200.

```tsx
// reengenhariaSisFrota/backend/src/app.module.ts
@Module({
  imports: [],
  // A rota de saúde não pertence a módulo de negócio: é o healthcheck do
  // compose, que faz o frontend esperar a API antes de subir.
  controllers: [SaudeController],
})
export class AppModule {}
```

```tsx
// reengenhariaSisFrota/backend/src/shared/controllers/saude.controller.ts
@Controller('saude')
export class SaudeController {
  constructor(@InjectDataSource() private readonly conexao: DataSource) {}

  @Get()
  async verificar(): Promise<{ status: string; banco: string }> {
    await this.conexao.query('SELECT 1');
    return { status: 'ok', banco: 'ok' };
  }
}
```

#### Configuração de Probes

**Requisito:** no `docker-compose.yml`, bloco `healthcheck:` com `test: ["CMD", "curl", "-f", "http://localhost:8080/api/saude"]`

```docker
# reengenhariaSisFrota/docker-compose.yml
services:

  # 1. Banco de Dados MariaDB
  database:
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 30s
      
  # 2. Backend (NestJS + TypeScript)
  backend:
      healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:3000/api/saude').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 5s
      timeout: 10s
      retries: 30
      start_period: 90s

  # 3. Frontend (React + SCSS)
  frontend:
    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:5173/').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 5s
      timeout: 10s
      retries: 30
      start_period: 90s

```

#### Sessão Stateless

**Requisito:** ausência de persistência de sessão no sistema de arquivos local do contêiner ou variáveis globais em memória.

Em `docker-compose.txt`, os serviços de `backend` e `frontend` não definem volumes de dados destinados ao armazenamento de sessões ou arquivos de estado em disco; os volumes mapeados para o `backend` e o `frontend` são utilizados para sincronização do código durante o desenvolvimento.

`sisfrota_db_volume`, montado em `/var/lib/mysql`, é um volume de dados persistente para o serviço de banco de dados `database`, de modo que os contêineres da aplicação permanecem sem estado, enquanto a retenção de dados fica restrita ao banco de dados relacional.

```docker
# reengenhariaSisFrota/docker-compose.yml
services:
  # 1. Banco de Dados MariaDB
  database:
    volumes:
      - sisfrota_db_volume:/var/lib/mysql

  backend:
    volumes:
      - ${API_HOST_DIRECTORY:-./backend}:/usr/src/app
      - /usr/src/app/node_modules

  frontend:
      - ${FRONT_HOST_DIRECTORY:-./frontend}:/usr/src/app
      - /usr/src/app/node_modules
      
volumes:
  sisfrota_db_volume:
    name: ${DB_VOLUME_NAME:-sisfrota_db_volume}
```

</aside>

<aside>

### Autenticação, Autorização e Gestão de Identidade (OAuth 2.0 / OIDC / Roles)

Garantia de acesso protegido obrigatório via IdP corporativo (Keycloak/MinhaUFMG) e controle fino de autorização por papéis (*RBAC/Claims*).

<aside>

- **Seção 7 (Gestão de segredos):** Veda o salvamento de senhas, chaves privadas, tokens ou credenciais de banco no código-fonte, em repositórios ou em imagens de contêiner;
- **Seção 9 (Gestão de configuração):** Exige que os parâmetros e arquivos de configuração fiquem fora da imagem do contêiner e permitam alternância dinâmica entre ambientes de desenvolvimento, testes e produção.
</aside>

#### Guards de Autenticação

**Requisitos:** nos controllers do backend, decoradores como `@UseGuards(JwtAuthGuard)` e validação de papéis como `@Roles('ADMIN')`.

O decorador `@UseGuards(...)` (como `@UseGuards(JwtAuthGuard)`), usado para validar permissões e papéis de usuário, não está presente.

```tsx
// reengenhariaSisFrota/backend/src/app.module.ts

```

#### Leitura de Cabeçalhos HTTP

**Requisito:** interceptadores no backend extraindo credenciais diretamente dos cabeçalhos repassados pelo proxy `Authorization: Bearer` ou `X-Auth-Request-User`.

Os métodos não utilizam o decorador de parâmetro `@Headers()` (por exemplo, `@Headers('authorization')` ou `@Headers('X-Auth-Request-User')`) para capturar informações diretamente da requisição HTTP.

No NestJS, interceptadores vinculados diretamente a um controller ou rota utilizam o decorador `@UseInterceptors(...)`. **Não existem decoradores** **@UseInterceptors(...)** declarados localmente sobre as classes de controllers, nem sobre qualquer um de seus métodos. A execução de algum interceptador nessa rota só ocorrerá se ele for aplicado de forma **global** (`app.module.ts` ou `main.ts`).

No NestJS, a forma padrão de registrar um interceptador global no módulo raiz é declarando-o na lista de `providers` com o token `APP_INTERCEPTOR`. O decorador `@Module` do `app.module.ts` contém apenas `imports` e `controllers`.

O `AppModule` importa o LegadoModule (`import { LegadoModule } from './shared/legado/descritor-do-legado'`), que possui um interceptador, mas cuja função é exclusivamente negocial e de apresentação dos dados.

```tsx
// reengenhariaSisFrota/backend/src/modules/\*/infrastructure/controllers/

```

#### Envio de Tokens no Frontend

**Requisito:** nos arquivos `*.service.ts` do frontend, configuração de cabeçalhos de requisição incluindo o token de acesso obtido na sessão.

Todas as chamadas HTTP utilizam a função nativa `fetch` diretamente. Nas rotas de escrita ou alteração (como `criar`, `atualizar`, `criarDefeito` e `atualizarDefeito`), o objeto `headers` define apenas `'Content-Type': 'application/json'`. Nas rotas de leitura ou remoção (como `listarTodas`, `estornar`, `fechar`, `listarDefeitos` e `excluirDefeito`), nenhum cabeçalho customizado é passado.

```tsx
// reengenhariaSisFrota/frontend/src/services/
```

</aside>

<aside>

### Gestão de Segredos e Configurações de Ambiente

Proteção de informações sensíveis e vedação total de credenciais gravadas diretamente no código ou imagem (*hardcoded*).

<aside>

- **Seção 7 (Gestão de segredos):** Veda o salvamento de senhas, chaves privadas, tokens ou credenciais de banco no código-fonte, em repositórios ou em imagens de contêiner;
- **Seção 9 (Gestão de configuração):** Exige que os parâmetros e arquivos de configuração fiquem fora da imagem do contêiner e permitam alternância dinâmica entre ambientes de desenvolvimento, testes e produção.
</aside>

#### Variáveis de Ambiente

**Requisito:** chamadas como `process.env.DB_PASSWORD` ou `this.configService.get('DB_HOST')` garantindo que os segredos sejam injetados em tempo de execução via Vault/ConfigMap.

`main.ts` garante o carregamento prévio das variáveis de ambiente (`.env`) antes da inicialização do TypeORM ou do NestJS e não há credenciais, senhas ou URLs fixas (*hardcoded*) no código de inicialização.

```tsx
// reengenhariaSisFrota/backend/src/main.ts
import './shared/config/ambiente';
```

#### Checagem de Ausência

**Requisito:** ausência de senhas, chaves privadas ou tokens em texto puro nos arquivos `.ts` ou no `Dockerfile`.

`docker-compose.yml` utiliza `env_file: - path: .env` (com `required: false`) para permitir a injeção de configurações externas sem alterar a imagem do contêiner; o serviço do backend recebe os parâmetros via variáveis de ambiente da rede interna ou repassa variáveis configuradas no `.env` e permite alternar dinamicamente a porta da API (`API_PORT`) e do banco (`DB_PORT`) através do ambiente ou do arquivo `.env` local.

Quanto a `app.module.ts`: a configuração do TypeORM recupera todas as credenciais de banco dinamicamente a partir do objeto `process.env`, mas o código utiliza o operador `??` para definir valores padrão em caso de ausência da variável.

Embora isso facilite o desenvolvimento local sem arquivo `.env`, o Guia da DTI veda o uso de senhas ou segredos expostos em arquivos de repositório: é preciso garantir que as variáveis `DB_PASSWORD` / `MariaDB_PASSWORD` sejam sempre injetadas pelo ambiente para que o valor `'123'` nunca seja utilizado.

```tsx
// reengenhariaSisFrota/docker-compose.yml
# 2. Backend (NestJS + TypeScript)
backend:
	environment:
	      NODE_ENV: ${NODE_ENV:-development}
	      DB_HOST: database
	      DB_PORT: 3306
	      DB_USER: ${MariaDB_USER:-root}
	      DB_PASSWORD: ${MariaDB_PASSWORD:-${DB_ROOT_PASSWORD:-123}}
	      DB_NAME: ${MariaDB_NAME:-${DB_NAME:-sisfrota}}
```

```tsx
// reengenhariaSisFrota/backend/src/app.module.ts
return {
	  type: 'mysql' as const,
	  host: tunel?.host ?? process.env.DB_HOST ?? 'localhost',
	  port: tunel?.port ?? (process.env.DB_PORT ? Number(process.env.DB_PORT) : 3306),
	  username: process.env.DB_USER ?? process.env.MariaDB_USER ?? 'root',
	  password: process.env.DB_PASSWORD ?? process.env.MariaDB_PASSWORD ?? '123',
	  database: process.env.DB_NAME ?? process.env.MariaDB_NAME ?? 'sisfrota',
```

</aside>

<aside>

### Logs, Auditoria e Proteção de Dados (Saída Padrão / LGPD)

Rastreabilidade estruturada enviada ao stdout sem gravar arquivos em disco e sem expor dados pessoais sensíveis ou credenciais

<aside>

- **Seção 3 (Requisitos Gerais) e Seção 10 (Logs e auditoria):** Proíbem salvar logs em arquivos e exigem a geração de logs estruturados lançados exclusivamente na saída padrão (*stdout*) do contêiner, vetando explicitamente o registro de senhas, tokens e dados pessoais;
- **Seção 17 (Requisitos de conformidade e proteção de dados):** Exige a observância estrita da Lei Geral de Proteção de Dados Pessoais (LGPD) e políticas institucionais de proteção.
</aside>

#### Saída Padrão (*stdout*)

**Requisito:** instanciação do logger padrão do NestJS (`Logger.log(...)`) ou `console.log` direcionado para a saída padrão, sem criar arquivos fisicamente no disco (`fs.writeFile('app.log')` é vedado).

`*.repository.interface.ts`  não contém código executável, logo não realizam gravação de arquivos de log em disco (neutralidade = conformidade).

Em `main.ts,` o subir a aplicação através do `NestFactory.create(AppModule)`, o NestJS direciona nativamente os logs de ciclo de vida da aplicação (como mapeamento de rotas e porta `3000`) para a saída padrão (`stdout`/`stderr`) do processo, atendendo à exigência.

```tsx
// reengenhariaSisFrota/backend/src/main.ts
async function bootstrap() {
  // Antes de o TypeORM conectar: o `synchronize` roda na criação do módulo,
  // então a conversão do banco local tem de acontecer aqui ou nunca mais.
  await migrarBancoLocal();

  const app = configurarAplicacao(await NestFactory.create(AppModule));
  // Criação do documento e setup da rota
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  await app.listen(3000, '0.0.0.0');
}
bootstrap();
```

#### Sanitização de Payloads

**Requisito:** interceptadores ou filtros globais de exceção que tratam erros omitindo dados pessoais e credenciais da saída do log.

`*.use.case.ts` lança exceções tratadas do framework NestJS (`NotFoundException` e `ConflictException`).

```tsx
// reengenhariaSisFrota/backend/src/modules/\*/application/use-cases/
if (!defeito) {
  throw n
  ew NotFoundException(`Defeito Nº ${id} não encontrado no catálogo.`);
}

```

</aside>

<aside>

### Validação de Entradas, Segurança de API e Limitação de Consultas

Prevenção de injeção de dados (SQLi/XSS) e controle de carga sobre o banco de dados por meio da limitação e paginação de resultados.

<aside>

- **Seção 3 (Requisitos Gerais):** Proíbe a execução de comandos diretos no SO, a disponibilização de consultas SQL diretas pelo usuário, o retorno de consultas sem imposição de limites de registros e obriga a verificação de tipo em *uploads*;
- **Seção 5.2 (Proxy reverso):** Trata da aplicação de políticas de segurança, controle de entrada e limitação da taxa de requisições (*rate limiting*);
- **Seção 15 (Gestão de vulnerabilidades):** Exige a identificação e a correção periódica de vulnerabilidades em código, bibliotecas e imagens base.
</aside>

#### Validação de DTOs

**Requisito:** decoradores de validação do `class-validator` (ex.: `@IsString()`, `@IsNotEmpty()`, `@MaxLength()`) nos arquivos DTO para sanitizar dados de entrada.

```tsx
// reengenhariaSisFrota/backend/src/modules/\*/application/use-cases/\*.dto.ts
export class CriarDefeitoCatalogoDto {
  @ApiProperty({ example: 'D-001' })
  @IsString()
  @IsNotEmpty()
  codigo!: string;

  @ApiProperty({ example: 'Suspensão gasta' })
  @IsString()
  @IsNotEmpty()
  nome!: string;
}
```

#### Paginação Restritiva

**Requisito:** consultas nos repositórios TypeORM aplicando obrigatoriamente limites de busca (ex.: `findAndCount({ take: limit, skip: offset })`), impedindo o retorno irrestrito de registros.

```tsx
// reengenhariaSisFrota/backend/src/modules/\*/infrastructure/database/typeorm/repositories/
export function lerPaginacao(
  page?: string,
  limit?: string,
  texto?: string,
): FiltroPaginado | null {
  const pediu = [page, limit, texto].some((v) => v !== undefined && v !== '');
  if (!pediu) return null;

  const pagina = Math.max(1, Math.floor(Number(page)) || 1);
  const limite = Math.max(1, Math.floor(Number(limit)) || 10);
  const procurado = (texto ?? '').trim();

  return { pagina, limite, texto: procurado || undefined };
}

```

</aside>