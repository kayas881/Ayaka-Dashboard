# Ayaka-Dashboard

A dashboard for my Discord bot, [Ayaka](https://github.com/kayas881/ayaka-discord-bot). I used the web app to give the bot’s profile settings a home outside Discord commands.

The [dashboard](src/app/dashboard/page.tsx) links to the [player profile](src/app/dashboard/user/page.tsx) and [server view](src/app/dashboard/guild/page.tsx). [Sign-in](src/lib/auth.ts) uses Discord through NextAuth. The [profile route](src/app/api/user/route.ts) reads and writes profile settings through MongoDB.

## Local setup

This is a separate Next.js app. Install the dependencies using its lockfile.

```bash
npm ci
npm run dev
```

For a local sign-in, configure `BOT_CLIENT_ID`, `BOT_CLIENT_SECRET`, `NEXTAUTH_SECRET`, and `MONGO` in `.env.local`. Set `NEXTAUTH_URL=http://localhost:3000` for the local app and register `http://localhost:3000/api/auth/callback/discord` with your Discord application. Use a development database and a test Discord app for the profile flow. Open `http://localhost:3000`.

The OAuth and database flow require those services. The bot game and its commands live in the companion repository.
