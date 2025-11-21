## <a name="introduction">🤖 Introdução</a>

Crie um aplicativo LMS SaaS do zero com autenticação de usuários, assinaturas e pagamentos usando Next.js, Supabase e Stripe! Você vai construir e implantar uma plataforma de ensino em tempo real com Vapi, integrar um agente de voz com IA e oferecer sessões de aprendizagem interativas e contínuas.

## <a name="tech-stack">⚙️ Ferramentas</a>

- **[Clerk](https://jsm.dev/converso-clerk)** é uma plataforma unificada para autenticação, gerenciamento de usuários e cobrança. Ela oferece componentes de UI incorporáveis, APIs flexíveis e dashboards administrativos para gerenciamento seguro de usuários. O Clerk também simplifica a gestão de assinaturas, permitindo definir planos, criar páginas de preços e controlar o acesso com base em níveis de assinatura — tudo em uma única solução.

* **[Next.js](https://nextjs.org/)** é um poderoso framework React que permite desenvolver aplicações web rápidas e escaláveis, com recursos como renderização no servidor, geração de páginas estáticas e rotas de API para construir aplicações full-stack.

* **[Sentry](https://jsm.dev/converso-sentry)** é uma ferramenta de rastreamento de erros e monitoramento de performance que ajuda desenvolvedores a corrigirem bugs mais rapidamente, fornecendo alertas em tempo real, stack traces e insights de desempenho.

* **[shadcn/ui](https://ui.shadcn.com/)** é uma biblioteca de componentes personalizável construída sobre Radix UI e Tailwind CSS. Ela oferece um sistema de design moderno e acessível, com componentes pré-construídos fáceis de personalizar e estender — ideal para criar UIs sofisticadas com pouco esforço.

- **[Supabase](https://supabase.com/)** é uma plataforma open-source de backend como serviço que fornece APIs instantâneas, assinaturas em tempo real, autenticação, armazenamento e um banco de dados PostgreSQL, permitindo criar aplicações seguras e escaláveis com facilidade.

* **[Tailwind CSS](https://tailwindcss.com/)** é um framework CSS baseado em utilitários que permite criar interfaces personalizadas aplicando classes diretamente no HTML, agilizando o processo de design.

* **[TypeScript](https://www.typescriptlang.org/)** é um superset do JavaScript que adiciona tipagem estática, oferecendo melhor suporte de ferramentas, qualidade de código e detecção de erros — ideal para aplicações de grande escala.

- **[Vapi](https://jsm.dev/converso-vapi)** é uma plataforma de IA de voz voltada para desenvolvedores, permitindo criar agentes de voz conversacionais com baixa latência, reconhecimento de fala e síntese de voz. Ela suporta conversas multilíngues, vozes personalizáveis e integração simples com diversos modelos e ferramentas de IA.

* **[Zod](https://zod.dev/)** é uma biblioteca de validação de esquemas com foco em TypeScript, fornecendo uma forma simples e expressiva de definir e validar estruturas de dados. Zod garante integridade ao capturar erros cedo durante o desenvolvimento.

## <a name="features">🔋 Funcionalidades</a>

👉 **Agentes de Voz com IA**: Faça sessões de tutoria com IAs que falam e são especialistas nos tópicos que você quer aprender.

👉 **Autenticação**: Cadastro e login seguros com Clerk; inclui Google e muitos outros provedores.

👉 **Cobrança e Assinaturas**: Gerencie facilmente planos, upgrades e detalhes de pagamento.

👉 **Favoritos e Histórico de Sessões**: Permite que os usuários organizem seu aprendizado salvando tutores e acessando sessões anteriores.

👉 **Reutilização de Código**: Use componentes reutilizáveis e uma base modular para desenvolvimento eficiente.

👉 **Criar Tutor**: Crie seus próprios tutores de IA escolhendo assunto, tópico e estilo de conversa.

👉 **Compatibilidade entre Dispositivos**: Design totalmente responsivo que funciona perfeitamente em todos os dispositivos.

👉 **Integração com Banco de Dados**: Utiliza Supabase para manipulação de dados em tempo real e necessidades de armazenamento.

👉 **UI/UX Moderna**: Design limpo e responsivo com Tailwind CSS e shadcn/ui para uma experiência elegante.

👉 **Stack Escalável**: Construído com Next.js para uma aplicação rápida, pronta para produção e fácil de escalar.

👉 **Busca**: Encontre tutores rapidamente com filtros robustos e barra de pesquisa.

E muito mais, incluindo arquitetura de código e reutilização.

## <a name="quick-start">🤸 Quick Start</a>

Siga estes passos para configurar o projeto localmente no seu computador.

**Pré-requisitos**

Certifique-se de ter instalado:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en)
- [npm](https://www.npmjs.com/) (Node Package Manager)

**Clonando o Repositório**

```bash
git clone https://github.com/adrianhajdin/saas-app.git
cd saas-app
```

**Instalação**

Instale as dependências do projeto com npm:

```bash
npm install
```

**Configurar Variáveis de Ambiente**

Crie um arquivo chamado .env na raiz do projeto e adicione:

```env
# Sentry
SENTRY_AUTH_TOKEN=

# Vapi
NEXT_PUBLIC_VAPI_WEB_TOKEN=

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Substitua os valores de placeholder com suas credenciais reais do ImageKit, NeonDB, Upstash e Resend.
Você pode obter essas credenciais inscrevendo-se no:[Supabase](https://supabase.com/dashboard), [Clerk](https://jsm.dev/converso-clerk), [Sentry](https://jsm.dev/converso-sentry), [Vapi](https://jsm.dev/converso-vapi).

**Rodando o Projeto**

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador para visualizar o projeto.