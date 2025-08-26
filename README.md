# Erbet Sweepstakes Platform

## ⚠️ IMPORTANT LEGAL DISCLAIMER

**This code is a technical prototype for educational purposes only.** Sweepstakes and gambling laws vary significantly by state and change frequently. Before launching any sweepstakes platform:

- **Retain qualified legal counsel** to review AMOE mechanics, age/jurisdiction rules, disclosures, tax reporting, KYC/AML compliance, and promotional terms
- Ensure compliance with all federal, state, and local laws
- Obtain necessary licenses and registrations
- Implement proper tax reporting (1099 forms for prizes over $600)
- Review terms with gaming law attorneys in each jurisdiction

**DO NOT LAUNCH THIS PLATFORM IN PRODUCTION WITHOUT PROPER LEGAL REVIEW.**

---

## 🎯 Overview

Erbet is a production-ready MVP for a U.S. sweepstakes gaming platform featuring:

### Dual-Currency System (Compliance-First)
- **Play Coins (PC)**: Purchasable, non-redeemable currency for entertainment
- **Sweep Coins (SC)**: Sweepstakes currency (NOT FOR SALE) - only granted via AMOE, promos, or bonuses
- **Clear UX distinction**: All interfaces clearly label currency types and redeemability

### Core Compliance Features
- ✅ **No Purchase Necessary** - Prominent AMOE (Alternate Method of Entry) flow
- ✅ **Age Gate** - 18+ verification with configurable minimum age
- ✅ **Geofencing** - IP and jurisdiction checks with allow/deny lists
- ✅ **KYC/AML** - Modular identity verification with provider adapters
- ✅ **Responsible Play** - Session limits, self-exclusion, loss caps
- ✅ **Audit Trails** - Immutable logging for all transactions and admin actions

### Gaming Features
- 🎲 **Provably Fair RNG** - Verifiable random number generation with seed rotation
- 🪙 **Coin Flip** - Classic heads/tails with 1:1 payout
- 🃏 **Hi-Lo Cards** - Guess higher/lower with variable odds
- 🎯 **Pick'em Games** - Choose from multiple outcomes with transparent scoring
- 📊 **Complete Game History** - All rounds stored immutably with verification data

### Financial Integration
- 🏦 **Plaid Integration** - Bank linking for PC purchases and SC redemptions
- 💰 **Double-Entry Ledger** - Full accounting system with transaction integrity
- 🔄 **Purchase Flow** - Play Coins only (never sell Sweep Coins)
- 💸 **Redemption Queue** - Manual approval process for SC redemptions

---

## 🏗️ Architecture

### Tech Stack
- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui
- **Backend**: NestJS (TypeScript), Prisma ORM, PostgreSQL
- **Caching**: Redis for rate limiting and sessions
- **Security**: JWT auth, helmet, CSRF protection, row-level security
- **Infrastructure**: Docker, Docker Compose (Terraform placeholders included)

### Project Structure
```
erbet/
├── apps/
│   ├── api/           # NestJS Backend API
│   └── web/           # Next.js Frontend
├── packages/
│   └── shared/        # Shared types and utilities
├── docker-compose.yml # Local development environment
└── README.md         # This file
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Docker and Docker Compose
- Git

### 1. Clone and Setup
```bash
git clone <repository-url>
cd erbet

# Install dependencies
npm install
```

### 2. Environment Configuration
```bash
# Copy environment files
cp apps/api/env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local

# Edit the files with your configuration
# See "Configuration" section below for details
```

### 3. Start with Docker
```bash
# Start all services (Postgres, Redis, API, Web)
npm run docker:up

# Wait for services to initialize, then run migrations and seed
npm run db:migrate
npm run db:seed
```

### 4. Access the Application
- **Frontend**: http://localhost:3000
- **API**: http://localhost:3001
- **API Documentation**: http://localhost:3001/api/docs
- **Database Studio**: `npm run db:studio`

### Test Accounts
```
👑 Admin:     admin@erbet.com / password123
🧪 Test User: test@example.com / password123 (KYC approved, has balances)
👤 New User:  newuser@example.com / password123 (needs KYC)
```

---

## ⚙️ Configuration

### Critical Environment Variables

#### API Configuration (`apps/api/.env`)
```bash
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/erbet_sweepstakes"

# Security
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_REFRESH_SECRET="your-super-secret-refresh-key-change-in-production"

# Compliance
MIN_AGE_DEFAULT=18
BLOCKED_STATES="WA,ID,NV"  # Consult legal for actual restrictions
ALLOWED_STATES=""          # If set, only these states allowed

# AMOE Limits
AMOE_DAILY_CAP_SC=10      # Max SC per user per day via AMOE
AMOE_IP_RATE_LIMIT=5      # Max AMOE requests per IP per hour
AMOE_SC_GRANT_AMOUNT=10   # SC granted per approved AMOE request

# Plaid (Banking)
PLAID_CLIENT_ID="your-plaid-client-id"
PLAID_SECRET="your-plaid-secret"
PLAID_ENV="sandbox"        # sandbox/development/production

# KYC Provider
KYC_PROVIDER="jumio"       # jumio/identitymind/mock
JUMIO_API_TOKEN="your-jumio-token"
JUMIO_API_SECRET="your-jumio-secret"
```

### Frontend Configuration (`apps/web/.env.local`)
```bash
NEXT_PUBLIC_API_URL="http://localhost:3001"
NEXT_PUBLIC_SITE_NAME="Erbet Sweepstakes"
```

---

## 🎮 Game Implementation

### Provably Fair System
All games use cryptographically secure random number generation:

1. **Server Seed**: Generated and hashed (public), revealed after rotation
2. **Client Seed**: Player-provided or auto-generated
3. **Nonce**: Incremental counter per user
4. **Result**: `SHA256(server_seed + client_seed + nonce)` → mapped to outcome

```typescript
// Example: Verify a coin flip result
const combined = `${serverSeed}:${clientSeed}:${nonce}`;
const hash = crypto.createHash('sha256').update(combined).digest('hex');
const randomValue = parseInt(hash.substring(0, 8), 16) / 0xffffffff;
const result = randomValue >= 0.5 ? 'heads' : 'tails';
```

### Game Types

#### 1. Coin Flip
- **Mechanics**: Predict heads or tails
- **Payout**: 1:1 (2x total return on win)
- **Currencies**: Both PC and SC accepted

#### 2. Hi-Lo Cards
- **Mechanics**: Guess if next card is higher or lower
- **Payout**: Variable based on card value and prediction
- **Special**: Ties result in refund

#### 3. Pick'em Games
- **Mechanics**: Choose from multiple weighted outcomes
- **Game Sets**: Sports, Dice, Color Wheel
- **Payout**: Variable odds based on probability

---

## 💰 Dual-Currency System

### Play Coins (PC)
- **Purpose**: Entertainment gaming only
- **Acquisition**: Purchased with real money via bank transfer
- **Redeemability**: **NOT REDEEMABLE** for cash or prizes
- **Usage**: Can be used to play all games
- **Display**: Green color coding, clear "not redeemable" labels

### Sweep Coins (SC)
- **Purpose**: Sweepstakes gaming with real prize potential
- **Acquisition**: 
  - AMOE (Alternate Method of Entry) - **FREE**
  - Daily bonuses and promotions
  - **NEVER SOLD DIRECTLY**
- **Redeemability**: **REDEEMABLE** for cash prizes after KYC
- **Usage**: Can be used to play all games
- **Display**: Gold/amber color coding, "redeemable" labels

### Critical Compliance Rules
- **Never sell SC directly** - only grant via AMOE or promotions
- **Prominent AMOE links** - "No Purchase Necessary" everywhere
- **Clear currency labeling** - users always know what they're using
- **Separate wallets and ledgers** - complete transaction segregation

---

## 🔐 Security & Compliance

### Authentication & Authorization
- **JWT** with short-lived access tokens (15 min) and refresh tokens (7 days)
- **OAuth** integration (Google) with account linking
- **Rate limiting** on all sensitive endpoints
- **Device fingerprinting** for fraud detection

### KYC (Know Your Customer)
- **Modular provider system** - easily swap between Jumio, IdentityMind, etc.
- **Document verification** - ID documents, address verification
- **Age verification** - DOB validation against ID
- **Risk scoring** - automated and manual review workflows

### Responsible Gaming
- **Self-exclusion** - temporary or permanent account restrictions
- **Session limits** - daily/weekly time limits
- **Loss limits** - spending caps for PC purchases
- **Reality checks** - periodic reminders during long sessions
- **Account deletion** - complete data removal option

### Fraud Prevention
- **Velocity monitoring** - unusual activity detection
- **Duplicate account detection** - device and document matching
- **Chargeback handling** - account freezing on payment disputes
- **Admin audit logs** - all actions tracked with IP and timestamps

---

## 📋 API Documentation

### Authentication Endpoints
```
POST /auth/register     # User registration with jurisdiction check
POST /auth/login        # Email/password authentication
GET  /auth/profile      # Current user information
POST /auth/refresh      # Token refresh
GET  /auth/google       # OAuth initiation
```

### Wallet & Transactions
```
GET  /wallets           # User wallet balances (PC/SC)
GET  /wallets/transactions  # Transaction history
POST /wallets/validate-integrity  # Ledger validation (testing)
```

### Games
```
GET  /games/info        # Game rules and provably fair info
POST /games/coinflip/play      # Play coin flip
POST /games/hilo/play          # Play hi-lo cards
POST /games/pickem/play        # Play pick'em games
GET  /games/{type}/history     # Game history by type
GET  /games/{type}/stats       # Statistics by game type
GET  /games/verify/{roundId}   # Verify provably fair result
```

### AMOE (Alternate Method of Entry)
```
POST /amoe/request      # Submit AMOE request for free SC
GET  /amoe/my-requests  # User's AMOE request history
GET  /amoe/info         # AMOE program information
```

### KYC Verification
```
POST /kyc/start         # Submit identity documents
GET  /kyc/status        # Check verification status
POST /kyc/webhook/*     # Provider webhooks (Jumio, etc.)
```

### Banking (Plaid)
```
POST /plaid/link/token      # Create Plaid Link token
POST /plaid/link/exchange   # Link bank account
GET  /plaid/accounts        # User's linked accounts
POST /plaid/purchase        # Purchase Play Coins
GET  /plaid/purchases       # Purchase history
```

### Admin
```
GET  /admin/dashboard       # Admin dashboard stats
GET  /admin/users          # User search and management
POST /admin/amoe/{id}/process  # Approve/reject AMOE requests
GET  /admin/game-rounds    # Game monitoring
```

---

## 🧪 Testing

### Unit Tests
```bash
# API tests
cd apps/api
npm run test

# Frontend tests
cd apps/web
npm run test
```

### E2E Tests (Planned)
- User registration → KYC → Bank linking → Purchase → Gaming → Redemption
- AMOE flow from submission to SC grant
- Admin workflows for user management and AMOE approval

### Testing Scenarios
1. **Jurisdiction Compliance**: Block users from restricted states
2. **Age Verification**: Reject under-18 registrations
3. **AMOE Rate Limiting**: Enforce daily/IP limits
4. **Currency Segregation**: Ensure PC/SC never mix inappropriately
5. **Provably Fair**: Verify game outcomes match seed calculations
6. **Responsible Play**: Enforce limits and self-exclusion

---

## 🚀 Deployment

### Production Checklist
- [ ] **Legal Review**: All mechanics reviewed by gaming law attorney
- [ ] **Compliance Audit**: AMOE, age verification, jurisdiction rules
- [ ] **Security Audit**: Penetration testing, code review
- [ ] **KYC Provider**: Production credentials configured
- [ ] **Banking**: Plaid production environment
- [ ] **Infrastructure**: Load balancing, monitoring, backups
- [ ] **Tax Compliance**: 1099 reporting system for prizes
- [ ] **Customer Support**: Dispute resolution and helpdesk

### Environment Variables for Production
```bash
NODE_ENV=production
DATABASE_URL="postgresql://user:pass@prod-db:5432/erbet"
REDIS_URL="redis://prod-redis:6379"

# Strong secrets (use password manager)
JWT_SECRET="256-bit-random-key"
JWT_REFRESH_SECRET="different-256-bit-key"

# Production services
PLAID_ENV="production"
KYC_PROVIDER="jumio"
SENTRY_DSN="your-error-tracking"

# Compliance settings (REVIEW WITH LEGAL)
BLOCKED_STATES="WA,ID,NV,UT,MT"  # Example - verify current laws
ALLOWED_STATES=""                # Or use allowlist approach
MIN_AGE_DEFAULT=21              # Some states require 21
```

### Docker Production Deployment
```bash
# Build production images
docker build -t erbet-api -f apps/api/Dockerfile .
docker build -t erbet-web -f apps/web/Dockerfile .

# Deploy with environment-specific compose file
docker-compose -f docker-compose.prod.yml up -d
```

---

## 📚 Legal & Compliance Resources

### Required Legal Documentation
- [ ] **Official Sweepstakes Rules** - Complete terms and conditions
- [ ] **Privacy Policy** - Data collection and usage
- [ ] **Terms of Service** - User agreements and limitations
- [ ] **AMOE Instructions** - Clear no-purchase-necessary instructions
- [ ] **Responsible Gaming Policy** - Problem gambling resources
- [ ] **Tax Documentation** - Prize reporting requirements

### Regulatory Considerations
- **State Gaming Commissions**: Some states require registration
- **FTC Guidelines**: Truth in advertising, material connections
- **COPPA**: Additional protections if any users under 13 (not applicable here)
- **ADA Compliance**: Website accessibility requirements
- **PCI DSS**: Payment card data security (if storing card data)

### Ongoing Compliance
- **Monthly Legal Reviews**: Changes in state laws
- **Quarterly Audits**: Financial and compliance audits
- **Annual Certifications**: Renewals and updates
- **Tax Reporting**: 1099s for winners, state reporting

---

## 🆘 Support & Troubleshooting

### Common Issues

#### Database Connection Errors
```bash
# Check if PostgreSQL is running
docker ps | grep postgres

# Reset database
docker-compose down
docker-compose up -d postgres
npm run db:migrate
npm run db:seed
```

#### API Authentication Issues
```bash
# Verify JWT secrets are set
grep JWT apps/api/.env

# Clear Redis cache
docker-compose exec redis redis-cli FLUSHALL
```

#### Plaid Integration Issues
```bash
# Check Plaid environment
echo $PLAID_ENV  # Should be 'sandbox' for testing

# Test Plaid credentials
curl -X POST https://production.plaid.com/link/token/create \
  -H 'Content-Type: application/json' \
  -d '{"client_id":"YOUR_CLIENT_ID","secret":"YOUR_SECRET"}'
```

### Development Commands
```bash
# Full reset (nuclear option)
npm run docker:down
docker volume prune
npm run docker:up
npm run db:migrate
npm run db:seed

# View logs
docker-compose logs api
docker-compose logs web
docker-compose logs postgres

# Database management
npm run db:studio     # Visual database browser
npm run db:migrate    # Run pending migrations
npm run db:seed       # Populate test data
```

---

## 🤝 Contributing

### Development Workflow
1. **Fork and Clone**: Standard GitHub workflow
2. **Environment Setup**: Copy `.env.example` files
3. **Feature Branch**: `git checkout -b feature/new-game`
4. **Testing**: Add tests for new functionality
5. **Legal Review**: Ensure compliance features maintained
6. **Pull Request**: Detailed description with compliance notes

### Code Standards
- **TypeScript**: Strict mode enabled
- **ESLint/Prettier**: Automatic formatting
- **Comments**: Document compliance-critical code
- **Testing**: Minimum 80% coverage for critical paths
- **Security**: No secrets in code, validate all inputs

### Compliance Guidelines for Contributors
- **Never bypass age verification** or jurisdiction checks
- **Always maintain PC/SC separation** in new features
- **Include legal disclaimer comments** in new files
- **Test AMOE flows** when adding new SC grant mechanisms
- **Document regulatory implications** of feature changes

---

## 📞 Contact & Legal

For technical questions about this prototype:
- **GitHub Issues**: Bug reports and feature requests
- **Discussions**: Architecture and implementation questions

For legal and compliance matters:
- **Consult qualified gaming law attorneys** in your jurisdiction
- **Review state gaming commission requirements**
- **Engage compliance consultants** for sweepstakes operations

---

## 📜 License & Disclaimer

This project is provided as-is for educational and development purposes. The contributors make no warranties about compliance with gaming laws or regulations. 

**You are solely responsible for ensuring compliance with all applicable laws before deploying any sweepstakes platform.**

---

**Built with ❤️ and ⚖️ (lots of legal considerations)**

*Remember: Great code + Legal compliance = Successful sweepstakes platform*