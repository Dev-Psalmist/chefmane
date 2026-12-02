# Chefmane

Chef mane is a restaurant website showcasing the menu, restaurant information and table reservation service. The menu features grilled fish, jollof rice, shawarma, salads, chicken and burgers.

Visitors can review the available meals and submit a table request through the reservation form.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Project details

- React and TanStack Start
- Tailwind CSS
- Vite
- Neon PostgreSQL for reservations

## Configuration

Set `DATABASE_URL` in the deployment environment and create the reservations table using `db/schema.sql`.

Restaurant contact details, opening hours and menu information are maintained in `src/data/site.js` and `src/data/menu.js`.