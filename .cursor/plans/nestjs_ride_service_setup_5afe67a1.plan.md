---
name: NestJS Ride Service Setup
overview: Set up a complete NestJS application with 5 modules (riders, drivers, pricing, rides, rides-bff) using TypeORM with SQLite, class-validator for DTO validation, and following NestJS best practices for separation of concerns.
todos:
  - id: init-project
    content: Initialize NestJS project with CLI and install dependencies (typeorm, sqlite3, class-validator, class-transformer)
    status: in_progress
  - id: setup-typeorm
    content: Configure TypeORM in app.module.ts with SQLite database
    status: pending
  - id: riders-module
    content: Create riders module with entity, DTOs, service, and controller
    status: pending
  - id: drivers-module
    content: Create drivers module with entity, DTOs, service, and controller (including availability filtering)
    status: pending
  - id: pricing-module
    content: Create pricing module with service implementing 3-tier pricing logic (standard, premium, shared)
    status: pending
  - id: rides-module
    content: Create rides module with entity, DTOs, service, controller (integrates pricing)
    status: pending
  - id: rides-bff-module
    content: Create rides-bff module that aggregates drivers and pricing for frontend
    status: pending
  - id: helper-docs
    content: Create ai_agent_helper.md and ai-rules/ folder with NestJS patterns documentation
    status: pending
isProject: false
---

# NestJS Ride Service Application Setup

## Project Structure

```
src/
├── app.module.ts
├── main.ts
├── modules/
│   ├── riders/
│   │   ├── riders.module.ts
│   │   ├── riders.controller.ts
│   │   ├── riders.service.ts
│   │   ├── entities/rider.entity.ts
│   │   └── dto/
│   │       ├── create-rider.dto.ts
│   │       └── update-rider.dto.ts
│   ├── drivers/
│   │   ├── drivers.module.ts
│   │   ├── drivers.controller.ts
│   │   ├── drivers.service.ts
│   │   ├── entities/driver.entity.ts
│   │   └── dto/
│   │       ├── create-driver.dto.ts
│   │       └── update-driver.dto.ts
│   ├── pricing/
│   │   ├── pricing.module.ts
│   │   ├── pricing.service.ts
│   │   └── dto/
│   │       └── calculate-price.dto.ts
│   ├── rides/
│   │   ├── rides.module.ts
│   │   ├── rides.controller.ts
│   │   ├── rides.service.ts
│   │   ├── entities/ride.entity.ts
│   │   └── dto/
│   │       ├── create-ride.dto.ts
│   │       └── update-ride.dto.ts
│   └── rides-bff/
│       ├── rides-bff.module.ts
│       ├── rides-bff.controller.ts
│       └── rides-bff.service.ts
├── ai_agent_helper.md
└── ai-rules/
    └── nestjs-patterns.md
```

## Key Implementation Details

### 1. Project Initialization and Dependencies

Initialize with NestJS CLI, then install:

- `@nestjs/typeorm`, `typeorm`, `sqlite3` - Database
- `class-validator`, `class-transformer` - DTO validation

### 2. Database Entities

**Rider Entity:**

- `id`, `name`, `email`, `phone`
- `location` (lat/lng as JSON or separate columns)
- `rating` (decimal)
- `totalRides` (number)

**Driver Entity:**

- `id`, `name`, `email`, `phone`
- `vehicleType`, `vehiclePlate`, `vehicleModel`
- `location` (lat/lng)
- `isAvailable` (boolean)
- `rating` (decimal)

**Ride Entity:**

- `id`, `riderId`, `driverId`
- `pickupLat`, `pickupLng`, `dropoffLat`, `dropoffLng`
- `distance`, `estimatedTime`
- `pricingTier` (standard/premium/shared)
- `price`, `status`, `createdAt`

### 3. Pricing Logic (`pricing.service.ts`)

Three tiers with base rates:

```typescript
const PRICING_TIERS = {
  standard: { baseFare: 2.50, perMile: 1.50, perMinute: 0.25 },
  premium:  { baseFare: 5.00, perMile: 2.50, perMinute: 0.50 },
  shared:   { baseFare: 1.50, perMile: 1.00, perMinute: 0.15 }
};
// Formula: baseFare + (distance * perMile) + (time * perMinute)
```

### 4. BFF Pattern (`rides-bff`)

Aggregates data from drivers and pricing services:

- `GET /rides-bff/available-drivers` - Returns drivers with pricing for all tiers
- Injects `DriversService` and `PricingService`
- Returns frontend-friendly response with driver info + price estimates

### 5. Validation DTOs (using class-validator)

```typescript
// Example: create-ride.dto.ts
class CreateRideDto {
  @IsNumber() riderId: number;
  @IsNumber() pickupLat: number;
  @IsNumber() pickupLng: number;
  @IsNumber() dropoffLat: number;
  @IsNumber() dropoffLng: number;
  @IsEnum(['standard', 'premium', 'shared']) pricingTier: string;
}
```

### 6. TypeORM Configuration (`app.module.ts`)

```typescript
TypeOrmModule.forRoot({
  type: 'sqlite',
  database: 'rideshare.db',
  entities: [Rider, Driver, Ride],
  synchronize: true, // Dev only
})
```

### 7. Helper Documentation

Create `ai_agent_helper.md` with:

- Backend patterns reference
- Module structure guidelines
- Extension points for interview

Create `ai-rules/` folder with:

- NestJS implementation patterns
- DTO validation rules
- Service layer best practices

## Module Dependencies

```
rides-bff
    ├── drivers (for availability)
    └── pricing (for price calculation)

rides
    ├── riders (validate rider exists)
    ├── drivers (assign driver)
    └── pricing (calculate price)
```