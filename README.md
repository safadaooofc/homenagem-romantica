# ❤️ Homenagem Romântica

Site de homenagem romântica em **HTML puro** - sem TypeScript, sem React, sem complexidade!

## 🚀 Deploy na Discloud

### Passo 1: Prepare o Código

```bash
# Clone ou extraia os arquivos
cd homenagem-romantica

# Inicialize um repositório Git
git init
git add .
git commit -m "Initial commit"
```

### Passo 2: Crie um Repositório no GitHub

1. Acesse [github.com/new](https://github.com/new)
2. Crie um repositório chamado `homenagem-romantica`
3. Faça push do código:

```bash
git remote add origin https://github.com/seu-usuario/homenagem-romantica.git
git branch -M main
git push -u origin main
```

### Passo 3: Deploy na Discloud

1. Acesse [discloud.app](https://discloud.app)
2. Clique em "Novo App"
3. Selecione "Git"
4. Conecte seu repositório GitHub
5. Deixe as configurações padrão (já estão no `discloud.config.json`)
6. Clique em "Deploy"

**Pronto!** Seu site estará online em poucos minutos! 🎉

## 📝 Personalizar o Site

### Mudar Mensagens

Edite o arquivo `index.html` e procure pela seção `const messages = [`:

```javascript
const messages = [
    {
        id: 1,
        title: "Seu Título",
        content: "Sua mensagem aqui"
    },
    // ... mais mensagens
];
```

### Mudar Data do Relacionamento

Procure pela linha:
```javascript
const startDate = new Date('2025-12-03T23:43:00').getTime();
```

E altere a data para a sua.

### Mudar Música do Spotify

Procure pelo `<iframe>` do Spotify e substitua o ID da música:
```html
<iframe src="https://open.spotify.com/embed/track/SEU_TRACK_ID?utm_source=generator&theme=0" ...>
```

## 🎨 Personalizar Cores

Procure pela seção `<style>` no `index.html` e altere as cores:

- `#ffd1dc` - Rosa claro
- `#ffb6c1` - Rosa médio
- `#e75480` - Rosa escuro
- `#d95a7e` - Rosa mais escuro

## 🔐 Painel Administrativo

- **Acesso:** Pressione a tecla **P** no site
- **Dados:** Registra visitantes usando `localStorage`
- **Estatísticas:** Total de visitantes, IPs únicos, média de visitas

## 📱 Responsivo

O site é totalmente responsivo e funciona em:
- ✅ Desktop
- ✅ Tablet
- ✅ Mobile

## 🛠️ Desenvolvimento Local

```bash
# Instale Node.js (se não tiver)
# https://nodejs.org/

# Execute o servidor
npm start

# Acesse em http://localhost:3000
```

## 📦 Estrutura de Arquivos

```
homenagem-romantica/
├── index.html              # Página principal (HTML + CSS + JS)
├── server.js               # Servidor Node.js
├── package.json            # Dependências
├── discloud.config.json    # Configuração Discloud
├── .gitignore              # Arquivos ignorados pelo Git
└── README.md               # Este arquivo
```

## ❓ Dúvidas?

Se tiver problemas com o deploy:

1. Verifique se o repositório está público
2. Confirme que o `package.json` está correto
3. Verifique os logs no dashboard do Discloud
4. Tente fazer um novo push para forçar o redeploy

## 💝 Customizações Futuras

Você pode adicionar:
- Galeria de fotos
- Contador de dias personalizável
- Mais mensagens
- Efeitos visuais adicionais
- Formulário de comentários

---

**Criado com ❤️ para sua homenagem romântica**
