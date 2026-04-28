# Pedro Filiphi · Site Institucional

Site estático em HTML, CSS e JavaScript puros. Pronto para publicação no Netlify.

---

## Estrutura

```
pedrofiliphi-site/
├── index.html              ← página única, bilíngue (PT/EN)
├── style.css
├── script.js
├── img/                    6 fotos do carrossel + Open Graph
└── logo/                   SVG vetorial + PNGs em 256/512/1024
```

---

## Como publicar (resumido)

### 1. Configure o Formspree
1. Crie conta gratuita em [formspree.io](https://formspree.io)
2. Crie um formulário com destino `contato@pedrofiliphi.com`
3. Copie o ID (8 caracteres, ex.: `xnnkqvbz`)
4. Em `index.html`, busque por `REPLACE_WITH_YOUR_FORMSPREE_ID` e substitua pelo ID

### 2. Suba para o Netlify
- Acesse [app.netlify.com/drop](https://app.netlify.com/drop)
- Arraste a **pasta inteira** (não só o `index.html` — precisa levar `img/` e `logo/` junto)

### 3. Configure o domínio `pedrofiliphi.com`
- Painel Netlify → Domain management → adicione o domínio
- No registrador, aponte DNS para `apex-loadbalancer.netlify.com`
- HTTPS automático em até 24h

---

## Mensagem inicial do WhatsApp

Quando alguém clica em qualquer botão de WhatsApp, abre a conversa já preenchida com:
- **Em português:** *"Olá, gostaria de uma consulta inicial."*
- **Em inglês:** *"Hello, I would like to request an initial consultation."*

A linguagem é detectada automaticamente pelo seletor PT/EN do site.

---

## Editar textos no futuro

Cada texto tem versão PT e EN, em atributos `data-pt` e `data-en`:

```html
<p data-pt="Texto em português" data-en="Text in English">Texto em português</p>
```

Para alterar: edite o valor de `data-pt`, `data-en`, **e** o texto interno (que é o que aparece antes do JS carregar).

---

## Próximos passos sugeridos

1. **Google Search Console** para tracking de buscas
2. **Inscrição na lista do Consulado Americano** em São Paulo (advogados que falam inglês)
3. **Parcerias com corretoras de imóveis premium** em Balneário Camboriú, Itajaí e Florianópolis
4. **LinkedIn em inglês** com 1 artigo curto/mês sobre temas como compra de imóvel por estrangeiros, sucessão internacional, etc.
