# TeT Gourmet – Confeitaria e Cia

> **By: Thialy Silva** · Bolos decorados, doces gourmet e salgados artesanais sob encomenda.

Landing page de página única desenvolvida em **HTML5, CSS3 e JavaScript puro** (sem dependências externas, além das fontes do Google Fonts), pensada para ser leve, responsiva, acessível e pronta para publicação no GitHub Pages.

---

## Prévia dos produtos

| Bolos decorados | Docinhos | Trufas artesanais | Salgados |
| :---: | :---: | :---: | :---: |
| ![Bolo decorado rosa com laços vermelhos e corações](imagens/bolo-rosa-lacos.jpg) | ![Brigadeiro tradicional, brigadeiro branco e brigadeiro de Ninho](imagens/docinhos-brigadeiros.jpg) | ![Trufas artesanais brancas, rosa e em formato de coração](imagens/trufas-artesanais.jpg) | ![Empadinhas, coxinhas e canudinhos recheados](imagens/salgados-mistos.jpg) |

---

## O que tem no site

- **Identidade visual própria:** paleta rosa-framboesa (`#dc4c70`), rosa-claro (`#ffd0d9`) e branco, com suporte automático a **modo claro e modo escuro** (`prefers-color-scheme`) e tipografia *Lobster Two* + *Nunito*.
- **Selo/Logo em SVG:** borda ondulada desenhada dinamicamente via JavaScript e texto escalável em unidades `cqw`.
- **Cardápio interativo com fotos reais:**
  - Filtro por categorias (*Tudo*, *Doces*, *Salgados*).
  - Miniaturas clicáveis nos itens com múltiplas fotos (*Bolos decorados*, *Docinhos* e *Salgados*).
  - Visualizador ampliado (**lightbox**) com navegação por botões e teclado (`Esc`, `←`, `→`).
- **Monte o seu bolo:** opções de massas, recheios, tamanhos (Aro 14 ao Aro 20) e valores.
- **Como encomendar & FAQ:** passo a passo, regra de **50% de adiantamento** para reserva de data e perguntas frequentes.
- **Contato direto pelo WhatsApp:** botões de chamada distribuídos pela página e botão flutuante.
- **Acessibilidade:** `lang="pt-BR"`, foco visível (`:focus-visible`), atributos ARIA e respeito a `prefers-reduced-motion`.

---

## Cardápio e valores

### Doces e Salgados
| Item | Opções | Valor |
| :--- | :--- | :--- |
| **Docinhos** | Brigadeiro, Brigadeiro de Ninho, Brigadeiro Branco, Beijinho e Moranguinho | R$ 110,00 *(o cento)* |
| **Bem-casado** | Clássico para festas e casamentos | R$ 120,00 *(o cento)* |
| **Surpresa de Uva** | Docinho especial | R$ 180,00 *(o cento)* |
| **Trufas** | Trufas artesanais | R$ 300,00 *(o cento)* |
| **Salgados** | Pastel, coxinha, bolinho misto, enroladinho de salsicha, pastel de forno, empadinha e canudinho | R$ 100,00 *(o cento)* |

### Bolos decorados (`Monte o seu bolo`)
- **Massas:** Amanteigada Branca · Amanteigada Chocolate · Massa de Torta de Chocolate
- **Recheios:** Brigadeiro · Brigadeiro Branco · Brigadeiro de Ninho · Brigadeiro de Moranguinho
- **Tamanhos:**
  - **Aro 14** *(10 a 12 pessoas)* — R$ 120,00
  - **Aro 15** *(12 a 16 pessoas)* — R$ 170,00
  - **Aro 18** *(20 a 22 pessoas)* — R$ 230,00
  - **Aro 20** *(30 a 32 pessoas)* — R$ 350,00

> **Agendamento:** 50% de adiantamento como garantia da data.

---

## Estrutura do projeto

```text
tet-gourmet-projeto/
├── index.html      # Página completa (HTML, CSS e JS)
├── imagens/        # Fotos otimizadas dos bolos, doces e salgados (18 arquivos .jpg)
├── CONTEXTO.md     # Notas do projeto, identidade visual e pendências
└── README.md       # Documentação do repositório
```

---

## Como visualizar localmente

Por ser um projeto estático sem processo de build, você pode:

1. Abrir o arquivo `index.html` diretamente no navegador, **ou**
2. Subir um servidor local simples na pasta do projeto:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000` no navegador.

---

## Configuração antes de publicar

Antes de divulgar o site, lembre-se de conferir as pendências listadas em [CONTEXTO.md](CONTEXTO.md), especialmente:

1. Trocar o número fictício no final do `index.html`:
   ```js
   var WHATSAPP = "5500000000000"; // DDI + DDD + número (apenas dígitos)
   ```
2. Confirmar as políticas de entrega/retirada e prazos nas *Dúvidas frequentes*.
3. Adicionar fotos de *Bem-casado* e *Surpresa de Uva* na pasta `imagens/` assim que estiverem disponíveis.

---

## Tecnologias

- HTML5 semântico
- CSS3 (Grid, Flexbox, Container Queries `cqw`, Custom Properties, Dark Mode)
- JavaScript Vanilla (DOM, IntersectionObserver, Lightbox acessível)
- Google Fonts (*Lobster Two* e *Nunito*)

---

Feito com carinho para a **TeT Gourmet – Confeitaria e Cia (By: Thialy Silva)**.
