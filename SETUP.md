# ShivshankarHotel — setup

This repository is a responsive restaurant-management app foundation for Shivshankar Family Restaurant.

## What works in this build
- Responsive dashboard with totals calculated from recorded orders and expenses.
- Menu list seeded with dishes and prices readable in the supplied menu photographs; menu availability toggle and add-item form.
- Order creation from a menu-based billing screen; order register.
- Expense entry and daily sales/expense summary.
- Browser-local preview mode when Supabase is not configured.
- Supabase sign-in and database queries when environment variables are configured.
- PWA manifest for install-to-home-screen support.

## Important status
This is a working starter/MVP, **not yet a production-complete restaurant system**. Kitchen workflow, table editor, inventory movements, customer CRM, credit ledger, staff invitations/permissions, GST invoice/PDF, payment reconciliation, QR customer checkout, realtime updates, backups and offline sync still need implementation and testing before live restaurant use. The UI marks those modules as planned rather than pretending they work. No fake sales are seeded.

## 1. Requirements
- Node.js 20+
- A Supabase project
- A deployment account (for example Vercel)

## 2. Configure database
1. Open your Supabase project → SQL Editor.
2. Run `supabase/schema.sql`.
3. In Authentication → Providers, enable Email.
4. Create the owner account in Authentication → Users.
5. Add that user's profile row:
   `insert into public.profiles(id, full_name, role) values ('AUTH_USER_UUID','Restaurant Owner','owner');`
6. For a real deployment, replace the broad team policies in `schema.sql` with role-aware policies before inviting staff. The starter policies are suitable only for a single trusted restaurant team.

## 3. Run locally
```bash
npm install
cp .env.example .env
# Fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm run dev
```
Without Supabase keys the app runs in local preview mode; records stay only in that browser/device and are not shared.

## 4. Build and deploy
```bash
npm run build
```
Deploy the generated `dist/` folder to a static host. Add the two Vite environment variables in the host's project settings. Never put a Supabase service-role key in frontend code.

## 5. Menu accuracy
The included seed list is a transcription of clearly readable dishes/prices from the five supplied photographs. Some photographed menu lines are unclear or have half/full variants; review the menu in the admin screen and correct/add those before publishing the QR menu. All entries are editable. Food photos were not fabricated.

## 6. No subscription requirement
The app contains no software subscription or premium feature paywall. Hosting, domain, database usage, SMS/WhatsApp services and payment-provider fees may still have independent costs depending on the services selected.
