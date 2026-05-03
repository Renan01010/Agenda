# 🏢 Sistema de Agendamento de Salas

Sistema web corporativo para reserva de salas com geração de código de acesso e validação pelo porteiro.

Documetação em: https://renantelesdeoliveira.atlassian.net/wiki/x/AQAF

---

## 📋 Sumário

- [Sobre o sistema](#sobre-o-sistema)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução local](#instalação-e-execução-local)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Modelagem do banco de dados](#modelagem-do-banco-de-dados)
- [Rotas da API](#rotas-da-api)
- [Fluxos principais](#fluxos-principais)
- [Testes](#testes)
- [Deploy](#deploy)
- [Roadmap](#roadmap)

---

## Sobre o sistema

Permite que funcionários reservem salas de reunião e recebam um código único por e-mail. O porteiro valida esse código em uma tela dedicada e libera a chave da sala. Administradores gerenciam salas e usuários via painel.

**Perfis de usuário:**

| Perfil | Acesso |
|---|---|
| `employee` | Reservar salas, cancelar próprias reservas, ver histórico |
| `gatekeeper` | Validar códigos de acesso |
| `admin` | Gerenciar salas, usuários e visualizar logs |

---

## Funcionalidades

### MVP (versão atual)
- Cadastro e login com e-mail e senha
- Listagem de salas disponíveis por data e horário
- Reserva de sala com validação de conflito de horário
- Geração de código único de 6 dígitos com expiração
- Envio do código por e-mail ao usuário
- Tela do porteiro para digitação e validação do código
- Cancelamento de reserva com invalidação imediata do código
- Log de todas as validações realizadas

### Futuras versões
- QR Code no e-mail e na tela de confirmação
- Painel administrativo completo
- Notificações via WhatsApp
- Regras de acesso por departamento
- App mobile (React Native)

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + Vite + TailwindCSS |
| Backend | Java 21 + Spring Boot 3 |
| Persistência | Spring Data JPA + Hibernate |
| Migrations | Flyway |
| Banco de dados | PostgreSQL 16 |
| Autenticação | Spring Security + JWT (JJWT) |
| E-mail | JavaMailSender + SendGrid (prod) / Mailpit (dev) |
| Build | Maven |
| Testes | JUnit 5 + MockMvc + Testcontainers |
| Deploy | Vercel (frontend) + Railway (backend) + Supabase (DB) |

---

## Pré-requisitos

- [Java 21](https://adoptium.net/) — recomendado via SDKMAN
- [Maven 3.9+](https://maven.apache.org/)
- [Docker](https://www.docker.com/) — para PostgreSQL e Mailpit locais
- [Git](https://git-scm.com/)
- [Node.js 20+](https://nodejs.org/) — apenas para o frontend

### Instalando o Java 21 com SDKMAN (recomendado)

```bash
# Instala o SDKMAN
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Instala o Java 21
sdk install java 21.0.3-tem

# Verifica a instalação
java -version
mvn -version
```

---

## Instalação e execução local

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/agendamento-salas.git
cd agendamento-salas
```

### 2. Suba os serviços de infraestrutura com Docker

```bash
docker compose up -d
```

Isso sobe:
- **PostgreSQL** na porta `5432`
- **Mailpit** na porta `8025` — acesse em `http://localhost:8025` para ver os e-mails enviados em desenvolvimento

### 3. Configure o backend

```bash
cd backend

# Copie o template de configuração local
cp src/main/resources/application-local.yml.example \
   src/main/resources/application-local.yml

# Edite as variáveis se necessário (veja seção de variáveis de ambiente)
# As configurações padrão já apontam para o Docker local

# Sobe a aplicação com o perfil local
# O Flyway roda as migrations automaticamente no primeiro boot
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

A API estará disponível em `http://localhost:8080/api`.

### 4. Configure o frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev   # sobe em http://localhost:5173
```

### Usuários iniciais

Inseridos automaticamente pelo script Flyway `V5__seed_users.sql`:

| E-mail | Senha | Perfil |
|---|---|---|
| `admin@empresa.com` | `Admin@123` | Administrador |
| `porteiro@empresa.com` | `Porteiro@123` | Porteiro |
| `funcionario@empresa.com` | `Func@123` | Funcionário |

> ⚠️ Altere essas senhas antes de ir para produção.

---

## Variáveis de ambiente

### Backend — `application-local.yml`

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/salas
    username: postgres
    password: senha123
    driver-class-name: org.postgresql.Driver

  jpa:
    hibernate:
      ddl-auto: validate      # Flyway cuida das migrations — nunca use create/update aqui
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

  flyway:
    enabled: true
    locations: classpath:db/migration

  mail:
    host: localhost            # Produção: smtp.sendgrid.net
    port: 1025                 # Produção: 587
    username:                  # Produção: apikey
    password:                  # Produção: SG.sua-api-key
    properties:
      mail:
        smtp:
          auth: false          # Produção: true
          starttls:
            enable: false      # Produção: true

app:
  jwt:
    secret: "sua-chave-secreta-com-minimo-256-bits-aqui"
    expiration-ms: 900000          # 15 minutos
    refresh-expiration-ms: 604800000  # 7 dias
  code:
    expiry-hours: 24
  mail:
    from: "noreply@empresa.com"

server:
  port: 8080
```

### Frontend — `.env`

```env
VITE_API_URL="http://localhost:8080/api"
```

---

## Estrutura do projeto

```
agendamento-salas/
│
├── backend/                                        # Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/empresa/salas/
│   │   │   │   ├── SalasApplication.java
│   │   │   │   ├── modules/
│   │   │   │   │   ├── auth/
│   │   │   │   │   │   ├── AuthController.java
│   │   │   │   │   │   ├── AuthService.java
│   │   │   │   │   │   └── dto/
│   │   │   │   │   │       ├── LoginRequest.java
│   │   │   │   │   │       ├── LoginResponse.java
│   │   │   │   │   │       └── RegisterRequest.java
│   │   │   │   │   ├── rooms/
│   │   │   │   │   │   ├── Room.java              # Entidade JPA
│   │   │   │   │   │   ├── RoomRepository.java
│   │   │   │   │   │   ├── RoomService.java
│   │   │   │   │   │   ├── RoomController.java
│   │   │   │   │   │   └── dto/
│   │   │   │   │   ├── bookings/
│   │   │   │   │   │   ├── Booking.java
│   │   │   │   │   │   ├── AccessCode.java
│   │   │   │   │   │   ├── BookingRepository.java
│   │   │   │   │   │   ├── BookingService.java
│   │   │   │   │   │   ├── BookingController.java
│   │   │   │   │   │   └── dto/
│   │   │   │   │   ├── gatekeeper/
│   │   │   │   │   │   ├── GatekeeperController.java
│   │   │   │   │   │   ├── GatekeeperService.java
│   │   │   │   │   │   ├── ValidationLog.java
│   │   │   │   │   │   └── dto/
│   │   │   │   │   └── notifications/
│   │   │   │   │       └── EmailService.java
│   │   │   │   └── shared/
│   │   │   │       ├── security/
│   │   │   │       │   ├── SecurityConfig.java
│   │   │   │       │   ├── JwtService.java
│   │   │   │       │   ├── JwtAuthFilter.java
│   │   │   │       │   └── UserDetailsServiceImpl.java
│   │   │   │       ├── exception/
│   │   │   │       │   ├── GlobalExceptionHandler.java
│   │   │   │       │   └── BusinessException.java
│   │   │   │       └── util/
│   │   │   │           └── CodeGenerator.java     # SecureRandom
│   │   │   └── resources/
│   │   │       ├── application.yml                # config base
│   │   │       ├── application-local.yml          # config local (no .gitignore)
│   │   │       ├── application-local.yml.example  # template para devs
│   │   │       └── db/migration/                  # scripts Flyway (versionados)
│   │   │           ├── V1__create_users.sql
│   │   │           ├── V2__create_rooms.sql
│   │   │           ├── V3__create_bookings.sql
│   │   │           ├── V4__create_access_codes_and_logs.sql
│   │   │           └── V5__seed_users.sql
│   │   └── test/
│   │       └── java/com/empresa/salas/
│   │           ├── modules/
│   │           │   ├── bookings/BookingServiceTest.java
│   │           │   └── gatekeeper/GatekeeperServiceTest.java
│   │           └── shared/util/CodeGeneratorTest.java
│   └── pom.xml
│
├── frontend/                                       # React + Vite
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Rooms.tsx
│   │   │   ├── BookingConfirm.tsx
│   │   │   ├── MyBookings.tsx
│   │   │   └── Gatekeeper.tsx
│   │   ├── components/
│   │   ├── services/
│   │   │   └── api.ts
│   │   └── main.tsx
│   ├── .env.example
│   └── package.json
│
├── docker-compose.yml
├── docs/
│   ├── API.md              # Documentação completa dos endpoints
│   └── ARCHITECTURE.md     # Decisões de arquitetura
└── README.md
```

---

## Modelagem do banco de dados

As tabelas são criadas e versionadas pelo **Flyway**. Os scripts ficam em `resources/db/migration/` e rodam automaticamente na ordem da versão (`V1`, `V2`, ...).

```sql
-- V1__create_users.sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(150)             NOT NULL,
    email         VARCHAR(255)             NOT NULL UNIQUE,
    password_hash VARCHAR(255)             NOT NULL,
    role          VARCHAR(20)              NOT NULL DEFAULT 'employee',
    created_at    TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- V2__create_rooms.sql
CREATE TABLE rooms (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    capacity    INT          NOT NULL,
    description TEXT,
    is_active   BOOLEAN      NOT NULL DEFAULT true
);

-- V3__create_bookings.sql
CREATE TABLE bookings (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    UUID                     NOT NULL REFERENCES users(id),
    room_id    UUID                     NOT NULL REFERENCES rooms(id),
    starts_at  TIMESTAMP WITH TIME ZONE NOT NULL,
    ends_at    TIMESTAMP WITH TIME ZONE NOT NULL,
    status     VARCHAR(20)              NOT NULL DEFAULT 'confirmed',
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),

    -- Impede double-booking: mesma sala no mesmo horário
    CONSTRAINT uq_room_slot UNIQUE (room_id, starts_at, ends_at)
);

-- V4__create_access_codes_and_logs.sql
CREATE TABLE access_codes (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id UUID        NOT NULL UNIQUE REFERENCES bookings(id),
    code       VARCHAR(6)  NOT NULL UNIQUE,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    used       BOOLEAN     NOT NULL DEFAULT false,
    used_at    TIMESTAMP WITH TIME ZONE
);

CREATE TABLE validation_logs (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id   UUID         NOT NULL REFERENCES bookings(id),
    code_entered VARCHAR(6)   NOT NULL,
    success      BOOLEAN      NOT NULL,
    validated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    validated_by VARCHAR(150) NOT NULL
);
```

### Entidade JPA — exemplo `Booking.java`

```java
@Entity
@Table(name = "bookings",
    uniqueConstraints = @UniqueConstraint(
        columnNames = {"room_id", "starts_at", "ends_at"}
    )
)
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "room_id", nullable = false)
    private Room room;

    @Column(name = "starts_at", nullable = false)
    private OffsetDateTime startsAt;

    @Column(name = "ends_at", nullable = false)
    private OffsetDateTime endsAt;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private BookingStatus status = BookingStatus.CONFIRMED;

    @Column(name = "created_at", nullable = false, updatable = false)
    private OffsetDateTime createdAt = OffsetDateTime.now();

    @OneToOne(mappedBy = "booking", cascade = CascadeType.ALL)
    private AccessCode accessCode;
}
```

### Geração do código seguro

```java
// shared/util/CodeGenerator.java
import java.security.SecureRandom;

public class CodeGenerator {
    private static final SecureRandom RANDOM = new SecureRandom();

    public static String generate() {
        // Gera número entre 100000 e 999999 (sempre 6 dígitos)
        int code = 100000 + RANDOM.nextInt(900000);
        return String.valueOf(code);
    }
}
```

> `SecureRandom` é criptograficamente seguro. Nunca use `Math.random()` para geração de códigos de acesso.

---

## Rotas da API

Base URL: `http://localhost:8080/api`

### Autenticação — `/api/auth`

| Método | Endpoint | Auth | Descrição |
|---|---|---|---|
| POST | `/auth/register` | Pública | Cadastro de novo usuário |
| POST | `/auth/login` | Pública | Login — retorna access + refresh token |
| POST | `/auth/refresh` | Refresh token | Renova o access token |
| POST | `/auth/logout` | JWT | Invalida o refresh token |

**Exemplo — login:**
```json
// POST /api/auth/login
// Request
{ "email": "funcionario@empresa.com", "password": "Func@123" }

// Response 200
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiJ9...",
  "user": { "id": "uuid", "name": "João Silva", "role": "employee" }
}
```

### Salas — `/api/rooms`

| Método | Endpoint | Auth | Descrição |
|---|---|---|---|
| GET | `/rooms` | JWT | Lista salas disponíveis |
| GET | `/rooms/{id}` | JWT | Detalhes de uma sala |
| POST | `/rooms` | Admin | Cria sala |
| PUT | `/rooms/{id}` | Admin | Edita sala |
| DELETE | `/rooms/{id}` | Admin | Desativa sala |

**Parâmetros de busca:**
```
GET /api/rooms?date=2025-06-10&startTime=14:00&endTime=16:00
```

### Reservas — `/api/bookings`

| Método | Endpoint | Auth | Descrição |
|---|---|---|---|
| POST | `/bookings` | JWT | Cria reserva e gera código |
| GET | `/bookings/my` | JWT | Lista reservas do usuário |
| DELETE | `/bookings/{id}` | JWT (dono) | Cancela reserva |

**Exemplo — criar reserva:**
```json
// POST /api/bookings
// Request
{
  "roomId": "uuid-da-sala",
  "startsAt": "2025-06-10T14:00:00-03:00",
  "endsAt":   "2025-06-10T16:00:00-03:00"
}

// Response 201
{
  "bookingId": "uuid",
  "room": { "name": "Sala A", "capacity": 10 },
  "startsAt": "2025-06-10T14:00:00-03:00",
  "endsAt":   "2025-06-10T16:00:00-03:00",
  "accessCode": {
    "code": "483921",
    "expiresAt": "2025-06-10T16:00:00-03:00"
  }
}
```

### Porteiro — `/api/gatekeeper`

| Método | Endpoint | Auth | Descrição |
|---|---|---|---|
| POST | `/gatekeeper/validate` | Gatekeeper | Valida o código digitado |
| GET | `/gatekeeper/logs` | Admin | Lista logs de validação |

**Exemplo — validar código:**
```json
// POST /api/gatekeeper/validate
// Request
{ "code": "483921" }

// Response 200 — válido
{
  "valid": true,
  "user": { "name": "João Silva" },
  "room": { "name": "Sala A" },
  "startsAt": "2025-06-10T14:00:00-03:00",
  "endsAt":   "2025-06-10T16:00:00-03:00"
}

// Response 422 — inválido
{
  "valid": false,
  "reason": "CODE_EXPIRED"
}
// Razões possíveis:
// CODE_NOT_FOUND | CODE_EXPIRED | CODE_ALREADY_USED | BOOKING_CANCELLED
```

---

## Fluxos principais

### Fluxo de reserva
1. Funcionário faz login e recebe o JWT
2. Consulta salas disponíveis informando data e horário
3. Seleciona a sala e confirma a reserva
4. Backend verifica conflito via `UNIQUE (room_id, starts_at, ends_at)`
5. Reserva criada → código de 6 dígitos gerado com `SecureRandom`
6. Código salvo com `expires_at = ends_at` da reserva (máximo 24h)
7. E-mail enviado com o código via `JavaMailSender`
8. Código exibido também na tela de confirmação

### Fluxo de validação pelo porteiro
1. Porteiro faz login com perfil `gatekeeper`
2. Digita o código fornecido pelo funcionário
3. Backend verifica em sequência:
   - Código existe em `access_codes`?
   - `expires_at` ainda não passou?
   - `used = false`?
   - Status da reserva é `confirmed`?
4. Se válido: marca `used = true` + registra log + retorna dados da reserva
5. Se inválido: registra tentativa no log + retorna motivo do erro

### Fluxo de cancelamento
1. Funcionário acessa "Minhas reservas"
2. Solicita cancelamento (permitido até 30 min antes do horário)
3. Backend valida a regra de tempo
4. Status da reserva muda para `cancelled`
5. Código associado é invalidado (`used = true`) na mesma transação JPA
6. Sala fica disponível para novas reservas

---

## Testes

```bash
cd backend

# Roda todos os testes
./mvnw test

# Roda com relatório de cobertura (JaCoCo)
./mvnw verify

# Relatório gerado em: target/site/jacoco/index.html
```

### Cobertura mínima esperada

| Classe | Tipo | O que valida |
|---|---|---|
| `CodeGeneratorTest` | Unitário | Código tem 6 dígitos, gerado por `SecureRandom` |
| `BookingServiceTest` | Unitário | Conflito de horário, regra de cancelamento (30 min) |
| `GatekeeperServiceTest` | Unitário | Todas as razões de rejeição do código |
| `BookingControllerTest` | Integração (Testcontainers) | `POST /bookings` com PostgreSQL real |
| `GatekeeperControllerTest` | Integração (Testcontainers) | `POST /gatekeeper/validate` |

---

## Deploy

### Backend — Railway

```bash
# 1. Crie um projeto no Railway e conecte o repositório GitHub
# 2. Configure root directory como /backend
# 3. O Railway detecta o pom.xml e usa Maven automaticamente
# 4. Adicione as variáveis de ambiente no painel do Railway:

SPRING_DATASOURCE_URL=jdbc:postgresql://host:5432/salas
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=senha-producao
APP_JWT_SECRET=chave-secreta-minimo-256-bits
SPRING_MAIL_HOST=smtp.sendgrid.net
SPRING_MAIL_PORT=587
SPRING_MAIL_USERNAME=apikey
SPRING_MAIL_PASSWORD=SG.sua-api-key
APP_MAIL_FROM=noreply@empresa.com
SPRING_PROFILES_ACTIVE=prod
```

### Frontend — Vercel

```bash
# 1. Conecte o repositório GitHub na Vercel
# 2. Configure root directory como /frontend
# 3. Adicione a variável de ambiente:

VITE_API_URL=https://sua-api.railway.app/api
```

### Banco de dados — Supabase

```bash
# 1. Crie um projeto no Supabase (free tier é suficiente para o MVP)
# 2. Vá em Settings > Database > Connection String (modo "URI")
# 3. Use a URI como valor de SPRING_DATASOURCE_URL no Railway
# 4. O Flyway executa as migrations automaticamente no primeiro boot
```

---

## Roadmap

- [x] MVP — reserva, código, porteiro, cancelamento
- [ ] QR Code no e-mail e na tela de confirmação
- [ ] Painel administrativo completo (salas, usuários, relatórios)
- [ ] Reagendamento de reservas
- [ ] Notificações via WhatsApp (Twilio / Z-API)
- [ ] Regras de acesso por departamento ou perfil
- [ ] Reservas recorrentes
- [ ] App mobile (React Native)
- [ ] Leitor de QR Code para o porteiro via câmera

---

## Contribuindo

```bash
git checkout -b feature/nome-da-feature
git commit -m "feat: descrição da mudança"
git push origin feature/nome-da-feature
# Abra um Pull Request para a branch main
```

Padrão de commits: `feat:` `fix:` `chore:` `test:` `docs:`

---

## Licença

MIT
