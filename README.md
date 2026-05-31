# 📚 NovaRead Platform

Plataforma profissional de Web Novels e Light Novels.

## Stack
- Frontend: Next.js 15 + React 19 + TypeScript
- Backend: NestJS + Prisma + PostgreSQL
- Infra: Docker, Redis, Meilisearch, MinIO

## Instalação
```bash
docker compose up -d
npm install
npm run dev

mkdir -p frontend/app
cat > frontend/app/page.tsx << 'EOF'
export default function Home() {
return <main className="p-8"><h1>📚 NovaRead</h1></main>;
}
