# Lista de presentes — Isabelli & Tiago

Site separado do site do casamento. Uma página só, sem build e sem
dependências: HTML, CSS e JavaScript em um arquivo. Para publicar, basta
servir esta pasta (Vercel, Netlify, GitHub Pages…).

## Arquivos

```
index.html               a lista inteira
assets/presentes/*.webp  a foto de cada presente (o nome é o código: P01, P02…)
assets/qrcode.js         gera o QR Code do Pix, sem depender de site de fora
assets/fontes/           fontes autohospedadas (licenças na mesma pasta)
```

## O que editar

Tudo fica no começo do `<script>` dentro do `index.html`.

| O quê | Onde | Situação |
|---|---|---|
| WhatsApp do "Já contribuí, avisar os noivos" | `CONFIG.whatsapp` | **falta preencher** (está o número de exemplo) |
| Chave, nome e cidade do Pix | `CONFIG.pixChave`, `pixNome`, `pixCidade` | preenchido |
| Presentes | `const PRESENTES = [...]` | 46 itens |
| Categorias | `const CATEGORIAS = [...]` | 5 |

Cada presente tem: `cod` (também é o nome da foto), `g` (categoria), `v`
(valor), `n` (nome), `d` (descrição) e `link` (link de pagamento do Mercado
Pago). Dois campos opcionais:

- `unico:true` — mostra a tarja "Único disponível";
- `dado:true` — marca como "Já presenteado": o item vai para o fim da lista,
  fica esmaecido e o botão de pagar some.

Para adicionar um presente, crie o link no Mercado Pago, inclua uma linha na
lista e coloque a foto em `assets/presentes/` com o mesmo código no nome.

O "ou 3x sem juros" aparece em presentes a partir de R$ 150. Ele só é verdade
se o parcelamento sem juros estiver ativado na conta do Mercado Pago (Seu
negócio → Configure os parcelamentos).
