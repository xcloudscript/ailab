# Hello World - GitHub Pages

Um projeto interativo e animado de "Hello World" hospedado no GitHub Pages, demonstrando o uso de HTML5, CSS3 e JavaScript vanilla para criar uma experiência visual imersiva.

## 🚀 Demo

Acesse a página ao vivo: [https://xcloudscript.github.io/ailab/](https://xcloudscript.github.io/ailab/)

## ✨ Funcionalidades

Este projeto implementa diversas animações e efeitos interativos:

### Animações Visuais
- **Efeito de Digitação**: O texto "Hello World!" aparece letra por letra com um cursor piscante, simulando digitação em tempo real
- **Partículas Flutuantes**: Sistema de 100 partículas animadas que flutuam pelo fundo da página
- **Conexões Dinâmicas**: Linhas que conectam partículas próximas, criando uma rede visual interativa
- **Gradiente Animado**: Fundo com cores em transição contínua através do espectro HSL

### Interatividade
- **Efeito 3D ao Mouse**: O container principal responde ao movimento do mouse com rotação 3D suave
- **Sparkles ao Clicar**: Cada clique na página gera um efeito de brilho com partículas que sobem
- **Design Responsivo**: Todas as animações se adaptam automaticamente ao redimensionamento da janela

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e elemento Canvas
- **CSS3**:
  - Animações e transições
  - Backdrop filter para efeito glassmorphism
  - Flexbox para layout centralizado
  - Keyframes para animações customizadas
- **JavaScript (Vanilla)**:
  - Canvas API para renderização de partículas
  - Event listeners para interatividade
  - RequestAnimationFrame para animações suaves
  - Classes ES6 para sistema de partículas

## 📁 Estrutura do Projeto

```
hello-world-github-pages/
├── index.html          # Página principal com HTML, CSS e JavaScript
└── README.md          # Documentação do projeto
```

## 🖥️ Como Visualizar Localmente

1. Clone o repositório:
```bash
git clone https://github.com/xcloudscript/ailab.git
cd ailab
```

2. Abra o arquivo `index.html` diretamente no seu navegador preferido ou use um servidor local:

```bash
# Usando Python 3
python -m http.server 8000

# Usando Node.js (com npx)
npx serve

# Usando PHP
php -S localhost:8000
```

3. Acesse `http://localhost:8000` no navegador

## 🎨 Características Técnicas

### Sistema de Partículas
- 100 partículas com movimento aleatório
- Detecção de proximidade para conexões visuais
- Opacidade e tamanho variados para profundidade
- Movimento contínuo em loop

### Performance
- Uso de `requestAnimationFrame` para animações otimizadas (60 FPS)
- Canvas responsivo que se adapta ao redimensionamento
- Remoção automática de elementos sparkle após animação

### Acessibilidade
- Viewport configurado para dispositivos móveis
- Charset UTF-8 para suporte internacional
- Estrutura semântica HTML5

## 📝 Histórico de Versões

- **v1.1** (2025-11-11): Adicionadas animações JavaScript interativas
  - Sistema de partículas com Canvas API
  - Efeitos 3D e sparkles
  - Gradiente animado

- **v1.0** (2025-11-11): Versão inicial
  - Página Hello World básica com CSS

## 👨‍💻 Autor

**Helias Rodrigues**
- GitHub: [@xcloudscript](https://github.com/xcloudscript)
- Email: helias.rodrigues@cloudscript.com.br
- Empresa: [CloudScript](https://cloudscript.com.br)

## 📄 Licença

Este projeto é de código aberto e está disponível para uso educacional e demonstração.

---

**Desenvolvido com Claude Code** - [Claude Code](https://claude.com/claude-code)
