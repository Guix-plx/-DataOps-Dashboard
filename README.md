# 📊 DataOps Dashboard

[![Tech](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20JS-blue)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![Backend](https://img.shields.io/badge/Backend-Supabase-green)](https://supabase.com/)
[![Hosting](https://img.shields.io/badge/Hosting-Vercel-black)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Painel de dados moderno e performático desenvolvido em **HTML, CSS e JavaScript puro**. Utiliza o **PostgreSQL (Supabase)** como banco de dados e conta com uma arquitetura **Serverless**, onde o navegador comunica-se diretamente com o backend via **Row Level Security (RLS)** e **Supabase Auth**.

---

## 🚀 Funcionalidades principais

- ⚡ **Sem Servidor:** Arquitetura direta navegador-banco (Serverless).
- 🔐 **Segurança Avançada:** Proteção de dados via RLS e autenticação via convite.
- 📈 **Visualização de Dados:** Cards, gráficos e alertas calculados diretamente no banco.
- 📂 **Central de Dados:** Importação inteligente de arquivos CSV com filtros dinâmicos.
- 💼 **Multi-setores:** Estrutura preparada para Financeiro, Comercial, Logística e TI.

---

## 🛠️ Estado Atual do Projeto

| Área | Situação |
|:--- |:--- |
| **Autenticação** (Login/Recovery) | ✅ Pronto |
| **Segurança** (Dashboard/RLS) | ✅ Pronto |
| **Banco de Dados** (Migrations 0001-0006) | ✅ Pronto |
| **Central de Dados** (Import/Filtros) | ✅ Pronto |
| **Análises** (Gráficos/KPIs) | ✅ Pronto |
| **Relatórios** | ✅ Funcional |
| **Setores Específicos** | 🚧 Em desenvolvimento (Dados de demo) |
| **Perfil & Notificações** | 🚧 Migrando para o Banco |

---

## 📂 Estrutura de Pastas

```text
index.html                 # Porta de entrada e roteamento
vercel.json                # Configurações de segurança e hosting
HTML/                      # Páginas da aplicação (Dashboard, Login, etc)
CSS/                       # Estilização modular por tela
JS/                        # Lógica de serviços, configuração e páginas
supabase/                  # Migrations SQL e templates de dados
```

---

## ⚙️ Configuração Rápida

### 1. Supabase Setup
1. Crie um projeto no [Supabase](https://supabase.com/).
2. Obtenha sua **URL** e **Public API Key** em *Project Settings -> API*.
3. Configure o arquivo `JS/config/supabase-config.js`:
   ```javascript
   export const SUPABASE_URL = "SUA_URL_AQUI";
   export const SUPABASE_PUBLISHABLE_KEY = "SUA_CHAVE_AQUI";
   ```

### 2. Banco de Dados
Execute os scripts SQL da pasta `supabase/migrations/` na ordem numérica (0001 a 0006) no Editor SQL do seu projeto Supabase.

### 3. Autenticação
- No menu **Authentication**, desative o cadastro público ("Allow new users to sign up").
- Adicione a URL do seu site e a página `HTML/cadastro.html` em **Redirect URLs**.

---

## 🌐 Deploy

O projeto está configurado para publicação estática na **Vercel**. Basta conectar seu repositório e realizar o deploy (Preset: Other).

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para usar e modificar!

---
*Desenvolvido para centralizar e otimizar a visualização de indicadores corporativos.*
