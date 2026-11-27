# TeT Gourmet – Confeitaria e Cia (by Thialy Silva)

Site de uma página (landing page) em HTML/CSS/JS puro, arquivo único: `index.html`.
Idioma: português do Brasil. Sempre responder e escrever os textos do site em português.

## Como continuar (cole isto no Antigravity)
> Leia o CONTEXTO.md e o index.html. Continue o desenvolvimento do site da TeT Gourmet de onde paramos, mantendo o design e a estrutura atuais. Faça apenas as alterações que eu pedir.

## Identidade visual (da logo)
- Rosa-framboesa `#dc4c70` (cor principal), rosa-claro `#ffd0d9`, branco.
- Fontes (Google Fonts): **Lobster Two** itálico (títulos/script) e **Nunito** (texto).
- Logo: selo ondulado rosa com fatia de bolo de morango, "TeT Gourmet", fita branca "CONFEITARIA E CIA" e "By: Thialy Silva". O selo é desenhado em SVG (gerado por JS) e todo o texto dele usa unidades `cqw` para escalar junto com o selo.
- Suporta modo claro e escuro (variáveis CSS em `:root`).

## Estrutura da página
Topo fixo com menu → Início (logo + chamada) → 3 destaques → Cardápio (abas Tudo/Doces/Salgados) → "Monte o seu bolo" (massas, recheios, tamanhos, 50% de adiantamento) → Como encomendar → Sobre → Dúvidas frequentes → Contato (WhatsApp) → Rodapé + botão flutuante de WhatsApp.

## Dados do negócio (confirmados pela dona)
**Bolos – massas:** Amanteigada Branca, Amanteigada Chocolate, Massa de Torta de Chocolate
**Bolos – recheios:** Brigadeiro, Brigadeiro Branco, Brigadeiro de Ninho, Brigadeiro de Moranguinho
**Bolos – tamanhos:**
- Aro 14, serve 10 a 12 pessoas – R$ 120,00
- Aro 15, serve 12 a 16 pessoas – R$ 170,00
- Aro 18, serve 20 a 22 pessoas – R$ 230,00
- Aro 20, serve 30 a 32 pessoas – R$ 350,00

**Regra de agendamento:** 50% de adiantamento como garantia da data (para a cliente e para a confeiteira).

**Salgados – R$ 100,00:** Pastel, Coxinha, Bolinho Misto, Enroladinho de Salsicha, Pastel de Forno, Empadinha, Canudinho
**Docinhos – R$ 110,00:** Brigadeiro, Brigadeiro de Ninho, Brigadeiro Branco, Beijinho, Moranguinho
**Bem-casado – R$ 120,00 · Surpresa de Uva – R$ 180,00 · Trufas – R$ 300,00**

## Pendências (perguntar à dona / completar)
1. **Número do WhatsApp:** no fim do `index.html`, trocar `var WHATSAPP="5500000000000";` pelo número real (DDI+DDD+número, só dígitos, ex.: 5584999999999).
2. **Unidade dos preços:** os preços de salgados, docinhos, bem-casado, surpresa de uva e trufas estão escritos como "o cento" (100 unidades). **Confirmar** se é isso mesmo.
3. Descrições curtas de bem-casado, surpresa de uva e trufas foram escritas como sugestão; revisar.
4. Respostas das "Dúvidas frequentes" sobre entrega/retirada e prazo de antecedência: confirmar a política real.
5. Adicionar: fotos dos produtos, Instagram, chave Pix (se quiser exibir), cidade/área de atendimento, horário de atendimento.
6. Quando houver domínio/hospedagem, atualizar o título e a meta description.

## Observações técnicas
- Sem dependências além das fontes do Google Fonts. Abrir `index.html` direto no navegador funciona.
- Não usar imagens externas sem necessidade; ao adicionar fotos, colocar em uma pasta `imagens/` e otimizar.
- Manter `lang="pt-BR"`, boa acessibilidade (foco visível, contraste) e layout responsivo.
- A versão anterior (mais simples) foi guardada como backup separado.
