This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Frontend File structure - 
apps/frontend/
├── src/
│ ├── app/              # Next.js App Router pages
│ ├── components/       # Reusable UI (Mirrors Figma Components)
│ │ ├── search/         # SearchInput, AutocompleteDropdown
│ │ ├── medical/        # SymptomChip, BodyMapSelector
│ │ ├── provider/       # DoctorCard, LabCard
│ │ └── shared/         # Button, Modal, Loader
│ ├── screens/          # Screen-specific layouts
│ ├── hooks/            # Custom React hooks
│ ├── services/         # API Client layer
│ ├── context/          # React Context providers
│ └── config/           # Environment variables
