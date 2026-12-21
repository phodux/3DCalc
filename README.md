# 3DCalc

Calculadora de custo e preço de venda para peças impressas em 3D. É uma página só (`index.html`), feita para usar no celular, sem instalação e sem servidor.

## Como usar

1. Abra a página (pelo GitHub Pages ou abrindo o `index.html` no navegador).
2. Em **Configurações**, ajuste o preço do kWh, o consumo, o preço pago e a vida útil das impressoras, o preço do filamento, a taxa de falha, o valor da sua hora e o markup.
3. Em **Calcular**, toque em **Enviar print do fatiador** e escolha o print da tabela de filamentos (Model / Support / Tower / Total e "Total time"). A calculadora lê a imagem, soma o filamento de todas as cores e mostra só o filamento total e o tempo, já preenchendo os campos. No computador, dá para colar o print com Ctrl+V. A leitura (OCR, com [Tesseract.js](https://github.com/naptha/tesseract.js)) roda no próprio aparelho; na primeira vez ela baixa o leitor (alguns MB) e precisa de internet. Confira os valores com o print.

   Ou digite o peso (g) e o tempo que o fatiador mostra, o seu tempo de trabalho e os extras. O preço aparece na barra de baixo.
4. **Salvar produto** guarda a peça na aba **Produtos**, onde dá para abrir, editar, excluir, imprimir a tabela de preços (ou salvar em PDF) e exportar CSV.

Os dados ficam no `localStorage` do navegador, só no aparelho onde foram digitados. Use **Baixar backup** / **Restaurar backup** para levar de um aparelho a outro.

## Como o preço é calculado (por peça)

| Item | Fórmula |
|---|---|
| Filamento | peso (g) ÷ 1000 × preço do kg ÷ peças na placa |
| Energia | watts ÷ 1000 × horas × preço do kWh ÷ peças na placa |
| Depreciação | preço pago ÷ vida útil (h) × horas ÷ peças na placa |
| Perdas por falha | (filamento + energia + depreciação) × taxa de falha |
| Mão de obra | minutos ÷ 60 × R$/hora ÷ peças na placa |
| Extras | soma dos extras (já por peça) |
| **Custo** | soma de tudo acima |

## Preço de venda

Escolha como chegar ao preço:

- **Markup:** você recebe, livre de taxas e imposto, o custo × markup.
- **Margem desejada (%):** lucro líquido como porcentagem do valor pago pelo comprador.
- **Lucro desejado (R$):** quanto quer ganhar por peça.
- **Preço alvo:** você informa o preço e a calculadora mostra o lucro e a margem.

O preço considera **imposto (%)**, **desconto de promoção (%)** e as taxas do **canal de venda**:

| Canal | Taxas consideradas |
|---|---|
| Venda direta | taxa da forma de pagamento (Pix, débito, crédito, outra; editáveis em Configurações) e frete, se for grátis |
| Mercado Livre | comissão do anúncio (Clássico ou Premium, editável), tarifa fixa abaixo de R$ 79 e frete descontado |
| Shopee | comissão e taxa fixa por faixa de preço (regras desde 01/10/2026), CNPJ/CPF, campanha e cupom próprio |
| TikTok Shop | comissão e tarifa por faixa, programa de taxa de envio (6%, até R$ 50) e frete adicional |

## Revenda para lojista (atacado)

Marque **Calcular preço para lojista** em um produto. O preço para o lojista é o preço ao consumidor (o seu preço de anúncio, ou outro que você digitar) dividido pelo markup do lojista (padrão 2×). O imposto vale; não há taxa de canal. A calculadora mostra o seu lucro e a sua margem, avisa se o preço ficar abaixo de 1,5× o custo ou der prejuízo, e calcula as faixas de desconto por quantidade definidas em Configurações → Atacado (padrão: 5+ peças −5%, 10+ peças −10%).

O resultado mostra o lucro líquido, a margem e o **ROAS** mínimo, ideal (margem de 15%) e excelente (margem de 30%) para anúncios pagos. As taxas dos marketplaces mudam: confira no seu anúncio.

## Valores padrão

| Configuração | Padrão |
|---|---|
| kWh | R$ 0,95 (confira na sua conta: valor ÷ kWh do mês) |
| Flashforge Creator 5 | 200 W, R$ 8.000, vida útil 5.000 h (estimativas) |
| Bambu Lab A1 | 95 W, R$ 4.000, vida útil 5.000 h (estimativas) |
| PLA | R$ 85/kg |
| Taxa de falha | 10% |
| Mão de obra | R$ 25/h |
| Markup | 3× |

O consumo das impressoras é uma estimativa. Um medidor de tomada mostra o valor real da sua máquina.

## Publicar no GitHub Pages

No repositório: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**. A calculadora fica em `https://<usuario>.github.io/3DCalc/`.
