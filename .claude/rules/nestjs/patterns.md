# NestJS Patterns

## Module Structure
Each feature is a self-contained module:
```
modules/users/
  users.module.ts        # Declares providers, imports, exports
  users.controller.ts    # Route handlers only — delegate all logic to service
  users.service.ts       # All business logic lives here
  dto/
    create-user.dto.ts
    update-user.dto.ts
    user-response.dto.ts
  entities/
    user.entity.ts
```

## DTOs with Validation
```typescript
import { IsEmail, IsString, MinLength, IsOptional } from 'class-validator'

export class CreateUserDto {
  @IsEmail()
  email: string

  @IsString()
  @MinLength(8)
  password: string

  @IsString()
  @IsOptional()
  name?: string
}
```

Enable globally in `main.ts`:
```typescript
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }))
```

## Controllers (thin — delegate everything)
```typescript
@Controller('users')
@UseGuards(JwtAuthGuard)
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.usersService.findOne(id) // no logic here
  }
}
```

## Services (all business logic)
```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User) private readonly userRepo: Repository<User>,
  ) {}

  async findOne(id: string): Promise<User> {
    const user = await this.userRepo.findOne({ where: { id } })
    if (!user) throw new NotFoundException(`User ${id} not found`)
    return user
  }
}
```

## Error Handling
- Use built-in exceptions: `NotFoundException`, `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `ConflictException`
- Never throw raw `Error` from a service
- Add exception filters for unexpected/unhandled errors

## Response DTOs
- Use `@Exclude()` on sensitive fields (password, tokens)
- Use `@Expose()` with `excludeExtraneousValues: true` for safe serialization
- Return `UserResponseDto` not raw entity from controllers
