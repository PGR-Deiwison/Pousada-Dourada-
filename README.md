# Pousada Maré Dourada — landing page

Landing page demonstrativa de uma pousada à beira-mar em São Miguel dos Milagres, Alagoas. Faz parte do portfólio da [EVLux Digital](https://www.evluxdigital.com.br).

> **Projeto demonstrativo.** A Pousada Maré Dourada é fictícia. Preços, depoimentos, endereço e comodidades são ilustrativos e servem só para a apresentação comercial.

## O que a página tem

- Abertura em tela cheia, com zoom lento na foto e textos que aparecem em sequência
- Menu fixo que começa transparente e fica verde ao rolar, com uma barra de progresso de leitura no topo
- Seções: refúgio, arquitetura e detalhes, acomodações, experiências, o destino, galeria, depoimentos, tarifas, localização e encerramento
- Janela de detalhes para cada suíte
- Botões de reserva que abrem o WhatsApp com a mensagem já escrita, além de um botão flutuante
- Seções que surgem ao rolar e fotos que aumentam ao passar o mouse, tudo desativado quando o aparelho usa "movimento reduzido"
- Layout responsivo para celular

## Estrutura

```
index.html            página completa (HTML, CSS e JavaScript)
assets/images/        fotos otimizadas em JPEG e o mapa ilustrativo em SVG
```

Não precisa de build nem de dependências: é só abrir o `index.html` no navegador.

## Publicar no GitHub Pages

1. Em **Settings → Pages**, escolha **Deploy from a branch**.
2. Selecione a branch `main` e a pasta `/ (root)` e salve.
3. Em alguns minutos o site fica no ar em `https://pgr-deiwison.github.io/Pousada-Dourada-/`.

## Para personalizar para um cliente

- Troque as fotos em `assets/images/` mantendo os mesmos nomes, ou altere os caminhos no `index.html`.
- Nos links `https://wa.me/?text=...`, coloque o número do cliente: `https://wa.me/55DDDNUMERO?text=...`.
- Substitua os textos entre colchetes, como `[HORÁRIOS DA POUSADA]` e `[NÚMERO]`.
- Troque o mapa ilustrativo por um mapa do Google com o endereço real.
- Troque os depoimentos demonstrativos por avaliações reais.

---

Desenvolvido por [EVLux Digital](https://www.evluxdigital.com.br)
