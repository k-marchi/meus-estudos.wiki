## 🌍 Acessibilidade na Web com WAI-ARIA  

Acessibilidade na web não é só um diferencial — é uma necessidade! Mas como garantir que seu site ou aplicativo seja realmente inclusivo para mais de **1 bilhão de pessoas** no mundo que vivem com algum tipo de deficiência? 🤔  
A resposta pode estar no **WAI-ARIA**! 🎯  

## 🤔 O que é WAI-ARIA?  
O **WAI (Web Accessibility Initiative)** é uma recomendação da **W3C** que define padrões para tornar a web mais acessível. Já o **ARIA (Accessible Rich Internet Applications)** é uma **extensão do HTML** que melhora a semântica e o dinamismo da interface, permitindo que leitores de tela e outros dispositivos assistivos interpretem melhor os elementos interativos.  

### 👥 Quem se beneficia com o WAI-ARIA?  
A acessibilidade não é apenas para pessoas com deficiência! O **WAI-ARIA** também ajuda:  

✅ **Idosos** 👴👵 que podem ter dificuldades com pequenas fontes ou baixa percepção de cores.  
✅ **Usuários com limitações temporárias** 🤕 (ex: um braço quebrado, dificultando o uso do mouse).  
✅ **Pessoas em ambientes desafiadores** 🌞 (ex: sob luz intensa, onde a tela tem pouco contraste).  

Criar experiências digitais acessíveis não é apenas uma obrigação, mas uma forma de incluir e conectar mais pessoas ao seu produto.  

---

## 🔎 Por que o HTML Semântico Nem Sempre é Suficiente?  
O HTML5 já possui **tags semânticas** como `<button>`, `<nav>`, `<section>`, que ajudam na acessibilidade. No entanto, em elementos **dinâmicos** (como modais, carrosséis e menus expansíveis), **os leitores de tela podem não interpretar corretamente**.  

O **WAI-ARIA complementa o HTML**, tornando a experiência mais clara e funcional para todos os usuários.  

---

## 🛠️ Exemplo Prático: Criando um Botão de Menu Acessível com WAI-ARIA  
Imagine que você está desenvolvendo um site e precisa criar um **botão de menu expansível** (tipo o **menu hambúrguer**). O desafio? Ele precisa ser acessível para todos os usuários, incluindo aqueles que utilizam **teclado ou leitores de tela**.  

### ❌ Exemplo Sem WAI-ARIA  

```html
<button id="menuButton" aria-expanded="false">Menu</button>
<ul id="menu" hidden>
  <li><a href="#">Item 1</a></li>
  <li><a href="#">Item 2</a></li>
  <li><a href="#">Item 3</a></li>
</ul>
``` 

### 🔴 Problemas:  
❌ O botão não informa que controla um menu.  
❌ Usuários de leitores de tela **não saberão se o menu está aberto ou fechado**.  
❌ **Não há suporte para navegação apenas pelo teclado**.  

---

### ✅ Código Corrigido com WAI-ARIA (Acessível e Funcional)  
```html
<button id="menuButton" aria-expanded="false" aria-controls="menu">Menu</button>

<nav id="menu" hidden>
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">Sobre</a></li>
    <li><a href="#">Contato</a></li>
  </ul>
</nav>
```
```js 
  const menuButton = document.getElementById("menuButton");
  const menu = document.getElementById("menu");

  menuButton.addEventListener("click", () => {
    const isExpanded = menuButton.getAttribute("aria-expanded") === "true";
    
    menuButton.setAttribute("aria-expanded", !isExpanded);
    menu.hidden = isExpanded;
  });

```

### 📌 O que esse código faz?  
✔ **`aria-expanded="false"`** → Informa se o menu está **aberto (`true`) ou fechado (`false`)**.  
✔ **`aria-controls="menu"`** → Conecta o botão ao **menu que ele controla**.  
✔ **`hidden`** → Esconde o menu quando não está visível para melhorar a experiência.  
✔ **JavaScript dinâmico** → Atualiza os atributos quando o usuário **clica no botão**.  

---

## 📚 Referências  
🔗 [Criando Componentes para Web - Acessibilidade na Prática com WAI-ARIA](https://dev.to/afonsopacifer/criando-componentes-para-web-01-acessibilidade-a11y-na-pratica-com-wai-aria-45ef)  
📺 [Vídeo sobre Acessibilidade e WAI-ARIA](https://www.youtube.com/watch?v=l_NBdzqYm44)  
