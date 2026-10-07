(function() {
    const texto = "Shigeo Kageyama, conhecido como Mob, é um garoto com poderes psíquicos muito fortes. Apesar de suas habilidades, ele tenta levar uma vida normal e melhorar como pessoa. Mob trabalha como assistente de Reigen Arataka, um homem que se apresenta como especialista em espíritos. Juntos, eles resolvem casos envolvendo espíritos e pessoas com problemas sobrenaturais. Mob costuma controlar suas emoções para não perder o controle de seus poderes. Quando seus sentimentos chegam ao limite, sua energia psíquica aumenta muito. Ao longo da história, ele enfrenta outros médiuns e espíritos perigosos. Nessas situações, Mob precisa aprender a usar seus poderes com responsabilidade. Ele também enfrenta dificuldades para se relacionar com outras pessoas. Com a ajuda de seus amigos, Mob começa a compreender melhor seus sentimentos. Ao mesmo tempo, ele descobre que existem pessoas que querem usar poderes psíquicos para dominar os outros. Mob enfrenta esses inimigos enquanto tenta proteger as pessoas importantes para ele. Durante sua jornada, ele aprende que seus poderes não definem quem ele é. A história acompanha seu crescimento e sua busca por uma vida mais equilibrada.";

    // Busca todos os elementos onde o texto pode ser inserido na página
    const alvos = document.querySelectorAll('textarea, [contenteditable="true"], .ql-editor, div[role="textbox"]');
    
    alvos.forEach(el => {
        el.focus();
        
        // Altera o valor interno simulando a propriedade nativa que o React escuta
        const valorDefinido = Object.getOwnPropertyDescriptor(window.HTMLTextAreaElement.prototype, "value");
        if (valorDefinido && valorDefinido.set) {
            valorDefinido.set.call(el, texto);
        } else {
            el.value = texto;
            el.innerText = texto;
        }

        // Dispara o evento de input simulando a digitação exata que ativa o 'debounced' do site
        const eventoInput = new Event('input', { bubbles: true, cancelable: true });
        el.dispatchEvent(eventoInput);
        
        const eventoChange = new Event('change', { bubbles: true, cancelable: true });
        el.dispatchEvent(eventoChange);
    });

    console.log("Injeção concluída! Verifique o contador.");
})();
