# Cloud iTpraTi - Website

Website corporativo para Cloud iTpraTi, provedor de cloud, hosting e soluções digitais para Angola e CPLP.

## 📋 Descrição

Website desenvolvido exclusivamente em **HTML5 e CSS3 puros**, sem dependências externas, JavaScript frameworks ou bibliotecas CSS. O site é totalmente responsivo, semântico e otimizado para SEO.

## 🎯 Características

- ✅ **HTML5 Semântico** - Estrutura clara e acessível
- ✅ **CSS3 Puro** - Sem frameworks, sem dependências
- ✅ **Responsivo** - Mobile-first, funciona em todos os dispositivos
- ✅ **Sem JavaScript Pesado** - Apenas vanilla JS para interatividade básica
- ✅ **Otimizado para SEO** - Meta tags, headings hierárquicos, alt text
- ✅ **Acessível** - WCAG 2.1 compliant, keyboard navigation
- ✅ **Performance** - Carregamento rápido, sem bloat

## 📁 Estrutura de Ficheiros

```
cloud-itprati-html/
├── index.html                          # Homepage
├── css/
│   ├── main.css                        # Ficheiro principal (importa todos)
│   ├── variables.css                   # Variáveis CSS e reset
│   ├── components.css                  # Componentes reutilizáveis
│   └── responsive.css                  # Media queries e responsividade
├── pages/
│   ├── about.html                      # Sobre Nós
│   ├── blog.html                       # Blog
│   ├── contact.html                    # Contacto
│   ├── partners.html                   # Parceiros & Revenda
│   └── servicos/
│       ├── hosting.html                # Hosting e Revenda
│       ├── alojamento.html             # Alojamento Online
│       ├── vps.html                    # VPS
│       ├── email.html                  # Email Corporativo
│       └── cloud.html                  # Cloud Solutions
├── assets/
│   ├── images/                         # Imagens
│   └── icons/                          # Ícones SVG
└── README.md                           # Este ficheiro
```

## 🎨 Design & Cores

### Paleta de Cores
- **Azul Primário**: `#0052CC`
- **Verde Complementar**: `#00A86B`
- **Branco**: `#FFFFFF`
- **Cinzento Escuro**: `#1F2937`

### Tipografia
- **Display/Headings**: Segoe UI, Helvetica Neue, sans-serif (bold)
- **Body**: Segoe UI, Helvetica Neue, sans-serif (regular)
- **Monospace**: Courier New, monospace

## 📱 Responsividade

O site utiliza media queries para adaptar-se a diferentes tamanhos de ecrã:

- **Mobile**: 0px - 640px
- **Tablet**: 641px - 1024px
- **Desktop**: 1025px+

## 🚀 Como Usar

### Localmente

1. Clone o repositório:
```bash
git clone https://github.com/chavesfilip/cloud-itprati-web.git
cd cloud-itprati-html
```

2. Abra `index.html` no seu navegador:
```bash
open index.html
```

Ou use um servidor local:
```bash
python -m http.server 8000
# ou
npx http-server
```

### Deploy

O website pode ser deployado em qualquer servidor web estático:

- **GitHub Pages**
- **Netlify**
- **Vercel**
- **AWS S3**
- **Qualquer servidor web tradicional**

Não há requisitos de build, compilação ou dependências. Basta fazer upload dos ficheiros.

## 🔍 SEO

O website inclui:
- Meta tags semânticas
- Open Graph tags para redes sociais
- Headings hierárquicos (h1, h2, h3)
- Alt text em imagens
- Sitemap pronto para adicionar
- robots.txt pronto para adicionar
- Schema.org markup

## ♿ Acessibilidade

- WCAG 2.1 Level AA compliant
- Keyboard navigation
- Focus visible styles
- ARIA labels onde necessário
- Contraste de cores adequado
- Skip links

## 📝 Páginas

### Homepage (`index.html`)
- Hero section com CTA
- Diferenciais (4 cards)
- Serviços em destaque (3 colunas)
- Testemunhos
- Programas especiais
- Footer

### Sobre Nós (`pages/about.html`)
- Missão, visão, valores
- História da empresa
- Valores detalhados
- Equipa
- Números/estatísticas

### Serviços (`pages/servicos/`)
- **Hosting** (`hosting.html`) - Planos e características
- **Alojamento Online** (`alojamento.html`) - SSD, PHP, MySQL
- **VPS** (`vps.html`) - Servidores virtuais
- **Email Corporativo** (`email.html`) - Email profissional
- **Cloud Solutions** (`cloud.html`) - IaaS, Backup, Storage

### Blog (`pages/blog.html`)
- Artigos em destaque
- Categorias
- Newsletter subscription
- Pagination

### Parceiros (`pages/partners.html`)
- Programa de revenda
- Benefícios
- Públicos-alvo
- Processo de parceria
- Modelos de preço

### Contacto (`pages/contact.html`)
- Formulário HTML
- Informações de contacto
- FAQ
- Redes sociais

## 🛠️ Customização

### Cores
Edite as variáveis CSS em `css/variables.css`:
```css
:root {
  --color-primary: #0052CC;
  --color-accent: #00A86B;
  /* ... mais variáveis */
}
```

### Tipografia
Adicione fontes Google em `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">
```

### Conteúdo
Edite o conteúdo HTML diretamente nos ficheiros `.html`.

## 📊 Performance

- Sem dependências externas
- Carregamento rápido
- Sem JavaScript pesado
- CSS minificado (opcional)
- Imagens otimizadas

## 🔐 Segurança

- Sem vulnerabilidades de dependências (sem dependências!)
- Headers de segurança recomendados
- Formulários com validação HTML5
- HTTPS recomendado para deploy

## 📄 Licença

© 2024 Cloud iTpraTi. Todos os direitos reservados.

## 👨‍💻 Autor

Desenvolvido com ❤️ para Angola e CPLP

---

## 📞 Suporte

Para dúvidas ou sugestões sobre o website:
- Email: suporte@cloudItprati.ao
- Telefone: +244 222 123 456
- Website: https://cloudItprati.ao

---

**Última atualização**: Janeiro de 2024
