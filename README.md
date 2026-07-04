# TikTok Shop Clone - Plataforma de Vendas e Checkout de Alta Conversão

Este é um clone completo e de alta performance de uma página de vendas estilo **TikTok Shop**, otimizada para dispositivos móveis com componentes interativos de persuasão (FOMO, contadores, alertas de compras em tempo real, avaliações reais e fake de clientes) integrado a um **Painel Administrativo completo** para controle e gerenciamento.

---

## 🛠️ Tecnologias Utilizadas

- **Next.js 16** (App Router & Server Actions)
- **React 19** & **TypeScript**
- **Tailwind CSS** para estilização visual premium
- **Prisma ORM** com suporte para SQLite (Local) e PostgreSQL (Produção)
- **Sharp** para compressão e corte de imagens enviadas
- **JWT & HTTP-Only Cookies** para autenticação robusta (com RBAC e 2FA/TOTP)
- **Firewall Middleware** com suporte a regras de exclusão/inclusão de IP por bloco CIDR

---

## 🚀 Como Executar o Projeto Localmente

### 1. Clonar o Repositório e Instalar Dependências
```bash
npm install
```

### 2. Configurar o Banco de Dados (SQLite Local)
O projeto vem configurado para usar SQLite por padrão para desenvolvimento rápido. Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="sua_chave_secreta_jwt_longa_e_segura"
TOTP_APP_NAME="TikTok Shop Pro"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 3. Executar Migrations e Popular Dados (Seed)
Envie o schema para o banco e rode o script de semente contendo usuários administrativos e o produto padrão com avaliações iniciais:

```bash
npx prisma db push
node prisma/seed.js
```

> **Acesso Administrativo Padrão:**
> - **E-mail:** `admin@tiktokshop.com`
> - **Senha:** `admin` (será solicitada a ativação da autenticação 2FA no primeiro login para segurança).

### 4. Executar Servidor de Desenvolvimento
```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no seu navegador. O painel administrativo estará acessível no endereço [http://localhost:3000/login](http://localhost:3000/login).

---

## 🛡️ Principais Funcionalidades

### Painel Administrativo (`/admin`):
- **Gestão de Produtos:** Upload automatizado de fotos e vídeos com otimização WebP e redimensionamento integrado.
- **Gerenciador de Cupons:** Definição de cupons de porcentagem ou valor fixo com restrição de uso.
- **Modulador de Avaliações:** Criação de comentários integrados (com fotos) para aumentar a conversão.
- **Modulador Visual (Tema):** Altere a cor primária (botões), secundária, bordas e CSS do checkout em tempo real.
- **Pixels de Rastreamento:** Integração com Meta Pixel, TikTok Pixel, Google Analytics e Google Tag Manager.
- **Firewall de IP:** Bloqueie ou libere visitantes pelo IP ou classe de rede (CIDR).
- **Exportação e Importação de Backups:** Backup JSON completo estruturado das tabelas do banco em um clique.
- **Logs de Auditoria:** Registro detalhado de atividades administrativas críticas.

---

## 📦 Build de Produção
Para compilar a aplicação otimizada para produção:

```bash
npm run build
```

E para iniciar:
```bash
npm run start
```
