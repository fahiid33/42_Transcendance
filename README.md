# ft_transcendence

Real-time multiplayer Pong with chat, built as the final web project of the 42 Network curriculum at 1337. Team of three.

**Stack:** NestJS · React · PostgreSQL (Prisma) · Socket.IO · Docker Compose

## What it does

- **Sign-in:** 42 intranet OAuth (Passport), JWT sessions, and optional two-factor authentication with an authenticator app (TOTP).
- **Live game:** multiplayer Pong over WebSockets, with matchmaking, power-ups and different maps.
- **Chat:** public, private and password-protected channels, direct messages, blocking, and channel roles (owner, admin) with ban, kick and timed mute.
- **Profiles:** display names, avatars, friends and online status, match history, wins, losses and ladder level.
- **Security basics:** hashed passwords (bcrypt), server-side validation of inputs (class-validator), and parameterised queries through Prisma.

## Architecture

| Service | Tech | Port |
|---|---|---|
| `front-end` | React | 3000 |
| `back-end` | NestJS REST API + Socket.IO gateway | 3001 |
| `dev-db` | PostgreSQL 16 | internal |

## Run it locally

1. Clone the repository.
2. Create `back-end/.env` with the database connection and your 42 OAuth app credentials.
3. Start everything:

   ```bash
   docker compose up --build
   ```

4. Open http://localhost:3000.

## Contact

Fahd Stitou · [Portfolio](https://fahd-stitou-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/fahdstitu/)
