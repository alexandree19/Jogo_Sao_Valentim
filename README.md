# 💝 Jogo de São Valentim - Mensagens de Amor

Um jogo 2D romântico onde sua namorada pode explorar um mundo e descobrir mensagens especiais de amor!

## 🎮 Como Jogar

1. **Abra o arquivo `index.html`** no navegador (Chrome, Firefox, Edge, etc.)
2. **Use as SETAS** do teclado para mover o personagem (coração)
3. **Pressione ESPAÇO** quando estiver perto de uma carta para ler a mensagem
4. **Objetivo**: Encontrar e ler todas as 12 cartas espalhadas pelo mapa!

## ✏️ Como Personalizar as Mensagens

Para colocar suas próprias mensagens românticas:

1. Abra o arquivo **`game.js`** em qualquer editor de texto
2. Procure por `// IMPORTANTE: AQUI VOCÊ PODE PERSONALIZAR SUAS MENSAGENS!` (está na linha 29)
3. Edite o texto dentro das aspas de cada carta:

```javascript
const cards = [
    { x: 100, y: 100, message: "Sua mensagem aqui! ❤️" },
    { x: 350, y: 150, message: "Outra mensagem linda! 🌟" },
    // ... continue editando as outras cartas
];
```

4. Salve o arquivo e recarregue a página no navegador!

## 🎨 Recursos do Jogo

- ✅ Visual pixel art com tema de São Valentim
- ✅ 12 cartas com mensagens personalizáveis
- ✅ Personagem em forma de coração
- ✅ Decorações animadas (corações flutuantes)
- ✅ Contador de progresso
- ✅ Indicador visual quando está perto de uma carta
- ✅ Mensagem de parabéns ao completar todas as cartas
- ✅ Interface bonita com cores românticas

## 💡 Dicas

- As cartas já lidas ficam cinzas com um ✓
- As cartas não lidas brilham em dourado quando você está perto
- Você pode ler as cartas em qualquer ordem!
- Explore todo o mapa para encontrar todas as mensagens

## 🚀 Compartilhando com sua Namorada

### Opção 1: Enviar os Arquivos
- Compacte a pasta inteira em um ZIP
- Envie para ela por e-mail, WhatsApp ou Dropbox
- Ela só precisa extrair e abrir o `index.html`

### Opção 2: Hospedar Online (Grátis)
- Crie uma conta no **GitHub Pages**, **Netlify** ou **Vercel**
- Faça upload dos 3 arquivos (index.html, style.css, game.js)
- Compartilhe o link para ela jogar direto no navegador!

## 📝 Adicionando Mais Cartas

Se quiser adicionar mais cartas:

1. No arquivo `game.js`, adicione mais objetos no array `cards`:
```javascript
{ x: 400, y: 200, message: "Mais uma mensagem especial! 💕" }
```

2. Atualize o contador no código:
   - Procure por `/12` e mude para o novo número total
   - Linha 223: `game.counter.textContent = \`Cartas lidas: ${game.cardsRead.size}/12\`;`

## 🎁 Feito com Amor

Este jogo foi criado especialmente para o Dia de São Valentim! 
Espero que sua namorada adore! ❤️

---

**Tecnologias**: HTML5, CSS3, JavaScript (Canvas API)
**Compatível**: Todos os navegadores modernos
**Instalação**: Não precisa instalar nada!
