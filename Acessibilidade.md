Acessibilidade na web não é só um diferencial — é uma necessidade! Mas como garantir que seu site ou aplicativo seja realmente inclusivo para mais de 1 bilhão de pessoas no mundo que vivem com algum tipo de deficiência? 🤔
A resposta pode estar no WAI-ARIA! 🎯

Mas… o que é isso? O WAI (Web Accessibility Initiative) é uma recomendação da W3C que define padrões para tornar a web mais acessível. Já o ARIA (Accessible Rich Internet Applications) é uma extensão do HTML que melhora a semântica e o dinamismo da interface, permitindo que leitores de tela e outros dispositivos assistivos interpretem melhor os elementos interativos.

E aqui vai um detalhe importante: acessibilidade não é só para pessoas com deficiência! 🧑‍🦯👩‍🦽
🚀 O WAI-ARIA também ajuda:
✅ Idosos 👴👵 que podem ter dificuldades com pequenas fontes ou baixa percepção de cores.
✅ Usuários com limitações temporárias 🤕 (ex: um braço quebrado, dificultando o uso do mouse).
✅ Pessoas em ambientes desafiadores 🌞 (ex: sob luz intensa, onde a tela tem pouco contraste).

Criar experiências digitais acessíveis não é apenas uma obrigação, mas uma forma de incluir e conectar mais pessoas ao seu produto.

Por que o HTML Semântico Nem Sempre é Suficiente?
O HTML 5 já tem tags semânticas como <button>, <nav>, <section>, que ajudam na acessibilidade. Mas, em elementos dinâmicos (ex: modais, carrosséis, menus expansíveis), os leitores de tela podem não interpretar corretamente. O WAI-ARIA complementa o HTML para tornar a experiência mais clara e funcional.

🛠️ Exemplo Prático: Criando um Botão de Menu Acessível com WAI-ARIA
Imagine que você está desenvolvendo um site e precisa criar um botão de menu expansível (tipo aqueles hambúrguer menus em sites responsivos). O desafio? Ele precisa ser acessível para todos os usuários, incluindo aqueles que utilizam teclado ou leitores de tela.
Sem o uso de WAI-ARIA, um simples <button> pode não informar corretamente que abre um menu. Vamos resolver isso!

![Exemplo de código sem usar WAI-ARIA](https://github.com/k-marchi/meus-estudos/blob/main/wai-aria-errado.png?raw=true)
 
🔴 Problemas:
❌ O botão não informa que controla um menu.
❌ Usuários de leitores de tela não saberão se o menu está aberto ou fechado.
❌ Não há suporte para navegação apenas pelo teclado.



✅ Código Corrigido com WAI-ARIA (Acessível e Funcional)

 ![Exemplo código utilizando WAI-ARIA](https://github.com/k-marchi/meus-estudos/blob/main/wai-aria-cert.png?raw=true)

 O que esse código faz?
 aria-expanded="false" → Diz se o menu está aberto (true) ou fechado (false).
 aria-controls="menu" → Conecta o botão ao menu que ele controla.
 hidden → Esconde o menu quando não está visível para melhorar a experiência.
 JavaScript dinâmico → Atualiza os atributos quando o usuário clica no botão.


Referências:
https://dev.to/afonsopacifer/criando-componentes-para-web-01-acessibilidade-a11y-na-pratica-com-wai-aria-45ef
https://www.youtube.com/watch?v=l_NBdzqYm44



