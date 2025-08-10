# Deploy guide (Vercel)

1. Create a Vercel account and import this repository.
2. For each project (frontend, admin, backend) set the root directory accordingly.
3. Add environment variables from .env.example in Vercel project settings.
4. Set domains:
   - pix.mixmcs.com.br -> frontend project
   - admin.mixmcs.com.br -> admin project
5. In registro.br add CNAME records for 'pix' and 'admin' pointing to the Vercel targets.
6. Run backend migrations and seed locally or via a one-off job:
   cd backend
   npm install
   npx prisma migrate deploy
   npx prisma generate
   npm run seed
