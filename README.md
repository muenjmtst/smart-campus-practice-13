# Smart Campus Room Availability Checker
Practice 13 continues the React/Vite implementation from [Practice 12](https://github.com/muenjmtst/software-engineering-practice-12/tree/e5366ceb4ad52f5ff7a4e683e837671dad6c0a64). The imported application, lockfile, tests and build configuration come from that revision. The checker uses fictional bookings in memory.

## Setup and verification
With Node.js 22 and npm, run the following from the repository root.

```sh
npm ci
npm test
npm run lint
npm run typecheck
npm run build
npm run dev
```

Open the local address printed by Vite. Choose Study Room A101, a future date, 10:30 and 121 minutes, then select **Check Availability**. To run just the request-level cases, use `npm test -- src/practice12.test.ts`.
