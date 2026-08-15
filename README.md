# 🎵 LÍRIO PRODUÇÕES — Gestão de Estúdio Musical

Sistema completo de gestão para estúdio musical com sincronização em nuvem via Firebase.

**Localização:** Angola, Uíge — Rua Comandante Nzagi  
**Contacto:** 922 299 323 | liriomongo@gmail.com  
**Código de acesso:** `ZAYI BETO`

---

## ✨ Funcionalidades

- 🔐 **Login protegido** — Código de acesso exclusivo
- 👥 **Cadastro de clientes** — Nome, telefone, email, endereço, observações
- 🧾 **Faturas** — Criação, preview, download e partilha de faturas profissionais
- 🎤 **Músicos agenciados** — Cadastro completo com estilos musicais africanos
- 📄 **Contratos** — Geração automática de contratos de agenciamento com cálculo de comissão
- ☁️ **Sincronização Firebase** — Dados na nuvem, acessíveis em qualquer dispositivo
- 📱 **PWA** — Instalável no telemóvel e computador
- 💾 **Backup local** — Exportação de dados em JSON

---

## 🚀 Como usar (rápido)

1. Abre o link do GitHub Pages no teu navegador
2. Digita o código de acesso: **`ZAYI BETO`**
3. Começa a usar!

---

## 🔧 Configuração do Firebase (OBRIGATÓRIO)

> ⚠️ **Sem configurar o Firebase, os dados não sincronizam na nuvem.** O app funciona offline com `localStorage`, mas perdes a sincronização entre dispositivos.

### Passo 1: Criar projeto no Firebase

1. Vai a [firebase.google.com](https://firebase.google.com) e faz login com a tua conta Google
2. Clica em **"Criar um projeto"**
3. Dá o nome: `lirio-producoes`
4. Desativa Google Analytics (não precisas)
5. Clica em **"Criar projeto"**

### Passo 2: Ativar Realtime Database

1. No menu lateral, clica em **"Criar"** → **"Realtime Database"**
2. Clica em **"Criar base de dados"**
3. Escolhe a localização **"eur3 (europe-west)"** (mais próxima de Angola)
4. Em **"Regras de segurança"**, escolhe **"Modo de teste"** (leitura/escrita abertas)
5. Clica em **"Ativar"**

### Passo 3: Ativar Autenticação Anónima

1. No menu lateral, vai a **"Authentication"**
2. Clica em **"Começar"**
3. Vai ao separador **"Sign-in method"**
4. Ativa **"Anonymous"** (Anónimo)
5. Clica em **"Guardar"**

### Passo 4: Obter credenciais

1. Vai a **Configurações do projeto** (engrenagem ⚙️) → **"Configurações do projeto"**
2. No separador **"Geral"**, desce até **"As tuas aplicações"**
3. Clica no ícone `</>` (Web)
4. Dá um nome à aplicação (ex: `lirio-web`)
5. Clica em **"Registar aplicação"**
6. Copia o bloco `firebaseConfig` (parece com isto):

```javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "lirio-producoes.firebaseapp.com",
  databaseURL: "https://lirio-producoes-default-rtdb.firebaseio.com",
  projectId: "lirio-producoes",
  storageBucket: "lirio-producoes.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

### Passo 5: Colar credenciais no código

1. Abre o ficheiro `index.html`
2. Procura por `// ===== FIREBASE CONFIG =====` (linha ~30)
3. Substitui o `firebaseConfig` pelo teu
4. Guarda o ficheiro

---

## 🐙 Como subir para o GitHub

### Passo 1: Criar repositório

1. Vai a [github.com](https://github.com) e faz login
2. Clica no botão **"+"** → **"Novo repositório"**
3. Nome: `lirio-producoes`
4. Deixa como **Público**
5. **NÃO** marques "Adicionar README" (já temos um)
6. Clica em **"Criar repositório"**

### Passo 2: Subir os ficheiros

**Opção A — Upload direto (mais fácil):**
1. No repositório criado, clica em **"uploading an existing file"**
2. Arrasta todos os ficheiros da pasta para a zona de upload
3. Clica em **"Commit changes"**

**Opção B — Git (avançado):**
```bash
git init
git add .
git commit -m "Primeiro commit"
git branch -M main
git remote add origin https://github.com/TEU-USUARIO/lirio-producoes.git
git push -u origin main
```

### Passo 3: Ativar GitHub Pages

1. No repositório, vai a **"Settings"** → **"Pages"** (no menu lateral)
2. Em **"Source"**, seleciona **"GitHub Actions"**
3. O workflow `.github/workflows/pages.yml` já está configurado — o deploy é automático!
4. Aguarda 1-2 minutos e o teu site estará online em:
   `https://teu-usuario.github.io/lirio-producoes/`

---

## 📱 Instalar no telemóvel / PC

### Android / iOS (Chrome/Safari):
1. Abre o link do GitHub Pages no Chrome ou Safari
2. Clica no menu do navegador → **"Adicionar à página inicial"** ou **"Instalar aplicação"**
3. O ícone aparece no ecrã inicial como uma app nativa

### Windows (Chrome/Edge):
1. Abre o link no Chrome ou Edge
2. Clica nos três pontos (⋮) → **"Instalar LÍRIO PRODUÇÕES"**
3. Ou clica no ícone de instalação na barra de endereço

---

## 🎨 Estilos musicais incluídos

Kizomba, Semba, Kuduro, Afro-house, Tarraxinha, Rebita, Kabetula, Marrabenta, Mapouka, Coupé-décalé, Zouglou, Afrobeat, Highlife, Soukous, Rumba congolesa, Benga, Bongo Flava, Genge, Kapuka, Kwaito, Amapiano, Gqom, Azonto, Hiplife, Palm-wine, Mbalax, Makossa, Bikutsi, Maringa, Funaná, Coladeira, Morna, Afro-trap, Afro-pop, Afro-R&B, Afro-soul, Afro-jazz, Afro-fusion, Tsapiky, Sega, Seggae, Taarab, Chimurenga, Jit, Sungura, Afro-swing, Afro-drill, Afro-gospel, Kwassa kwassa, Ndombolo, Lingala e mais.

---

## 💡 Dicas

- **Backup:** Vai a **Configurações → Exportar dados** para guardar um ficheiro JSON no teu computador
- **Dados offline:** Mesmo sem internet, o app funciona e sincroniza quando voltares online
- **Múltiplos dispositivos:** Com o Firebase configurado, os mesmos dados aparecem no PC e no telemóvel
- **Segurança:** O código de acesso `ZAYI BETO` é local. Para maior segurança, considera adicionar autenticação por email no Firebase mais tarde

---

## 🛠️ Tecnologias

- HTML5 + CSS3 + Vanilla JavaScript
- Firebase Realtime Database
- Firebase Anonymous Authentication
- GitHub Pages (hospedagem gratuita)
- Progressive Web App (PWA)

---

## 📄 Licença

Uso exclusivo de **LÍRIO PRODUÇÕES — Estúdio Musical**  
Angola, Uíge — Rua Comandante Nzagi  
Tel: 922 299 323 | liriomongo@gmail.com
