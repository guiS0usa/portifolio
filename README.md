# Meu Portfólio Profissional

Portfólio profissional moderno e responsivo desenvolvido com HTML, CSS e JavaScript puro.

## 🚀 Características

- ✅ Design moderno e responsivo
- ✅ Animações suaves e interativas
- ✅ Seções completas: Sobre, Habilidades, Projetos e Contato
- ✅ Navegação suave entre seções
- ✅ Otimizado para diferentes dispositivos
- ✅ Pronto para GitHub Pages

## 📁 Estrutura do Projeto

```
postifolio/
│
├── index.html                    # Página principal
├── styles.css                    # Estilos e design
├── script.js                     # Interatividade e animações
├── README.md                     # Este arquivo
├── COMO-ADICIONAR-PROJETOS.md    # Guia para adicionar seus apps
├── .gitignore                    # Arquivos ignorados pelo Git
└── imagens/                      # Pasta para imagens dos projetos
    └── README.md                 # Instruções para imagens
```

## 🛠️ Tecnologias Utilizadas

- HTML5
- CSS3 (com CSS Variables e Grid/Flexbox)
- JavaScript (Vanilla JS)
- Font Awesome (ícones)
- Google Fonts (via sistema)

## 📝 Como Personalizar

### 1. Informações Pessoais

Edite o arquivo `index.html` e atualize:

- **Nome**: Substitua "Guilherme Sousa" pelo seu nome
- **Título profissional**: Altere "Desenvolvedor Web Full Stack"
- **Email**: Substitua "seu-email@exemplo.com"
- **Telefone**: Atualize com seu número
- **Localização**: Adicione sua cidade e estado
- **Links sociais**: Atualize os links do GitHub e LinkedIn

### 2. Seção Sobre

Na seção "Sobre Mim", personalize:
- Descrição pessoal
- Estatísticas (projetos, anos de experiência, clientes)

### 3. Habilidades

Na seção "Habilidades", você pode:
- Adicionar ou remover habilidades
- Ajustar os percentuais de cada habilidade
- Alterar os ícones (usando Font Awesome)

### 4. Projetos

Na seção "Projetos":
- Substitua os projetos de exemplo pelos seus
- Adicione imagens reais dos projetos
- Atualize os links do GitHub e demos
- Ajuste as tecnologias utilizadas

### 5. Cores e Estilo

No arquivo `styles.css`, na seção `:root`, você pode personalizar:

```css
:root {
    --primary-color: #6366f1;    /* Cor primária */
    --secondary-color: #8b5cf6;  /* Cor secundária */
    --accent-color: #ec4899;     /* Cor de destaque */
    /* ... outras cores */
}
```

## 🚀 Como Publicar no GitHub Pages

### Passo 1: Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com)
2. Clique em "New repository"
3. Nome do repositório: `seu-usuario.github.io` (substitua pelo seu nome de usuário)
4. Marque como "Public"
5. Clique em "Create repository"

### Passo 2: Fazer Upload dos Arquivos

#### Opção A: Via Git (Recomendado)

```bash
# No terminal, navegue até a pasta do projeto
cd "C:\Users\Guilherme Sousa\OneDrive\Documentos\Área de Trabalho\postifolio"

# Inicialize o repositório Git
git init

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "Initial commit: Portfólio profissional"

# Adicione o repositório remoto (substitua SEU-USUARIO pelo seu username)
git remote add origin https://github.com/SEU-USUARIO/SEU-USUARIO.github.io.git

# Envie os arquivos
git branch -M main
git push -u origin main
```

#### Opção B: Via Interface do GitHub

1. No seu repositório no GitHub, clique em "uploading an existing file"
2. Arraste todos os arquivos do projeto
3. Clique em "Commit changes"

### Passo 3: Ativar GitHub Pages

1. No repositório do GitHub, vá em **Settings**
2. No menu lateral, clique em **Pages**
3. Em "Source", selecione a branch **main** e pasta **/ (root)**
4. Clique em **Save**
5. Aguarde alguns minutos para o site ser publicado
6. Seu portfólio estará disponível em: `https://SEU-USUARIO.github.io`

## 📱 Responsividade

O portfólio é totalmente responsivo e funciona em:
- 💻 Desktop
- 📱 Tablets
- 📱 Smartphones

## 🎨 Recursos Visuais

- Gradientes modernos
- Animações suaves
- Efeitos de hover
- Transições fluidas
- Menu mobile responsivo

## 🔧 Funcionalidades

- Navegação suave entre seções
- Menu mobile com toggle
- Animações ao rolar a página
- Barras de habilidades animadas
- Formulário de contato (requer backend para funcionar)
- Destaque do link ativo na navegação

## 📧 Formulário de Contato

O formulário de contato atualmente apenas mostra um alerta. Para funcionar completamente, você precisa:

1. **Opção 1**: Configurar um backend (Node.js, PHP, etc.)
2. **Opção 2**: Usar um serviço como [Formspree](https://formspree.io/) ou [EmailJS](https://www.emailjs.com/)
3. **Opção 3**: Usar `mailto:` link simples

### Exemplo com EmailJS:

```javascript
// Adicione no script.js
emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', contactForm)
    .then(() => {
        alert('Mensagem enviada com sucesso!');
        contactForm.reset();
    }, (error) => {
        alert('Erro ao enviar mensagem. Tente novamente.');
    });
```

## 🌟 Melhorias Futuras

- [ ] Adicionar modo claro/escuro
- [ ] Integrar formulário de contato com backend
- [ ] Adicionar mais animações
- [ ] Criar versão em inglês
- [ ] Adicionar blog/artigos
- [ ] Integrar com APIs externas

## 📄 Licença

Este projeto é livre para uso pessoal e comercial.

## 👨‍💻 Autor

**Guilherme Sousa**

- GitHub: [@seu-usuario](https://github.com/seu-usuario)
- LinkedIn: [Seu Perfil](https://linkedin.com/in/seu-perfil)
- Email: seu-email@exemplo.com

## 🙏 Agradecimentos

- Font Awesome pelos ícones
- Comunidade de desenvolvedores por inspiração

---

⭐ Se este projeto te ajudou, deixe uma estrela no repositório!

