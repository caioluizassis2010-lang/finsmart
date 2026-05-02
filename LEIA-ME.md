# 🚀 FinSmart — Guia Completo de Deploy

## 📁 Estrutura do projeto

```
finsmart/
├── index.html       ← app completo
├── manifest.json    ← configuração PWA
├── sw.js            ← service worker (offline)
├── icons/
│   ├── icon-192.png ← ícone do app (você cria)
│   └── icon-512.png ← ícone grande (você cria)
└── LEIA-ME.md       ← este arquivo
```

---

## 1️⃣ RODAR LOCAL NO COMPUTADOR (grátis, sem internet)

### Opção A — VS Code (recomendado)
1. Baixe o VS Code: https://code.visualstudio.com
2. Instale a extensão **Live Server** (botão Extensions, buscar "Live Server")
3. Abra a pasta `finsmart/` no VS Code
4. Clique em **"Go Live"** no canto inferior direito
5. Acesse `http://localhost:5500` no navegador ✅

### Opção B — Python (se já tiver instalado)
```bash
cd finsmart
python3 -m http.server 8080
# Acesse: http://localhost:8080
```

### Opção C — Node.js
```bash
cd finsmart
npx serve .
# Acesse o endereço que aparecer no terminal
```

> ⚠️ Não abra o `index.html` diretamente no navegador (file://...)
> O PWA precisa de um servidor HTTP para funcionar.

---

## 2️⃣ CRIAR OS ÍCONES DO APP

Você precisa de dois arquivos PNG:
- `icons/icon-192.png` — 192×192 pixels
- `icons/icon-512.png` — 512×512 pixels

### Como criar (grátis):
1. Acesse https://realfavicongenerator.net
2. Faça upload de qualquer imagem sua (logo, foto)
3. Baixe o pacote e copie os PNGs para a pasta `icons/`

Ou use o Canva (https://canva.com) e exporte em PNG nos tamanhos certos.

---

## 3️⃣ INSTALAR COMO APP NO CELULAR (PWA)

### Android (Chrome):
1. Abra o site no Chrome do celular
2. Toque nos 3 pontos (⋮) no canto superior direito
3. Selecione **"Adicionar à tela inicial"**
4. Confirme → o app aparece igual a um app nativo ✅

### iPhone (Safari):
1. Abra o site no Safari
2. Toque no botão de compartilhar (□↑)
3. Selecione **"Adicionar à Tela de Início"**
4. Confirme ✅

> O app funciona offline depois de instalado (Service Worker faz cache).

---

## 4️⃣ PUBLICAR NA WEB (Vercel — grátis)

### Passo a passo:

**A) Criar conta no GitHub**
1. Acesse https://github.com e crie uma conta (grátis)
2. Clique em **"New repository"**
3. Nome: `finsmart`, marque **Public**, clique em Create

**B) Fazer upload dos arquivos**
1. Na página do repositório, clique em **"uploading an existing file"**
2. Arraste todos os arquivos da pasta `finsmart/` (incluindo a pasta `icons/`)
3. Clique em **"Commit changes"**

**C) Publicar no Vercel**
1. Acesse https://vercel.com e clique em **"Sign up"**
2. Escolha **"Continue with GitHub"**
3. Clique em **"Add New Project"**
4. Selecione o repositório `finsmart`
5. Clique em **"Deploy"** — aguarde ~30 segundos
6. Seu app estará em: `https://finsmart-seuusuario.vercel.app` ✅

**D) Domínio personalizado (opcional)**
- Na Vercel, vá em Settings → Domains
- Adicione seu domínio (ex: `finsmart.com.br`)
- Configure o DNS conforme instruções da Vercel

---

## 5️⃣ LOGIN COM GOOGLE

Para ativar o login com Google, siga estes passos:

**A) Criar projeto no Google Cloud**
1. Acesse https://console.cloud.google.com
2. Clique em **"Novo Projeto"** → dê um nome (ex: FinSmart)
3. No menu, vá em **APIs e Serviços → Tela de permissão OAuth**
4. Selecione **Externo** → preencha o nome do app e seu e-mail
5. Salve

**B) Criar credenciais OAuth**
1. Vá em **APIs e Serviços → Credenciais**
2. Clique em **"+ Criar credenciais" → ID do cliente OAuth**
3. Tipo: **Aplicativo Web**
4. Nome: FinSmart
5. Origens JavaScript autorizadas:
   - `http://localhost:5500` (para testes locais)
   - `https://finsmart-seuusuario.vercel.app` (sua URL na Vercel)
6. Clique em **Criar**
7. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`)

**C) Configurar no app**
1. Abra o arquivo `index.html`
2. Procure por: `SEU_GOOGLE_CLIENT_ID_AQUI`
3. Substitua pelo ID copiado no passo anterior
4. Salve e faça novo deploy

---

## 6️⃣ NETLIFY (alternativa ao Vercel)

1. Acesse https://netlify.com → Sign up com GitHub
2. Clique em **"Add new site" → "Import from Git"**
3. Selecione o repositório `finsmart`
4. Clique em **Deploy site**
5. URL gerada automaticamente ✅

---

## 🔐 SEGURANÇA E DADOS

- Os dados ficam salvos no **localStorage** do navegador (no dispositivo)
- Não são enviados para nenhum servidor
- Para sincronizar entre dispositivos, futuramente pode-se integrar com Firebase ou Supabase
- Para backup, use a função de exportar PDF

---

## 🆘 PROBLEMAS COMUNS

| Problema | Solução |
|----------|---------|
| App não abre (file://) | Use Live Server ou Python |
| PWA não instala | Precisa de HTTPS (Vercel/Netlify já tem) |
| Login Google não funciona | Verifique o Client ID e as origens autorizadas |
| Dados sumindo | Não limpe o cache/histórico do navegador |
| Gráficos não aparecem | Verifique conexão com a internet (CDN) |

---

## 📞 PRÓXIMOS PASSOS SUGERIDOS

- [ ] Criar ícones personalizados
- [ ] Publicar na Vercel
- [ ] Configurar login Google
- [ ] Instalar no celular como PWA
- [ ] Adicionar domínio próprio

---

*FinSmart — Gerado com FinSmart App Builder*
