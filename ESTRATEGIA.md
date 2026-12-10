# LP Registro de Marca — Instamarcas

Solicitante: Jeferson · Webdesigner: Paulo Jr
Página: `lp/index.html` (HTML estático, sem dependências além do Google Fonts)

## 1. Estratégia e promessa central

- **H1:** "Proteja o nome do seu negócio com o registro da sua marca." Afirmação direta, sem promessa de resultado. O subtítulo traz os termos do anúncio (registro de marca no INPI), mantendo o message match. A pergunta original do anúncio segue no `og:title`.
- **Promessa:** orientação especializada em registro de marcas no INPI, com análise de viabilidade da marca e atendimento online para todo o Brasil.
- **Alavanca:** informar por que registrar (o direito de uso exclusivo vem do registro no INPI), em tom informativo, seguido do processo em 4 etapas claras.
- **Conversão:** um único caminho, o WhatsApp, com o mesmo CTA em todos os botões.
- **Conceito visual:** a digital do logo vira metáfora: "seu nome é a sua digital no mercado".

## 2. Estrutura da página

| # | Seção | Função |
|---|---|---|
| 0 | Header fixo (logo + CTA) | CTA sempre visível no desktop |
| 1 | Hero | H1 do anúncio, para quem é, CTA, 3 entregas |
| 2 | Por que registrar | O que a lei garante com o registro |
| 3 | Como funciona | 4 etapas: orientação, viabilidade, protocolo no INPI, acompanhamento |
| 4 | Para quem é | MEI, microempresa, autônomo/pessoa física |
| 5 | Para quem é + Como atendemos | Carrossel com públicos e forma de atendimento |
| 6 | FAQ | Objeções reais: necessidade, complexidade, quem já usa o nome, abrangência, próximo passo |
| 7 | CTA final | Fechamento com o conceito da digital |
| 8 | Rodapé | Logo e dados legais (pendentes) |
| — | Botão flutuante de WhatsApp | Em todas as rolagens |

## 3. Copy

Toda a copy está no `index.html`. Foi escrita só com as informações do briefing: sem números, prazos, preços, depoimentos ou garantias.

- **CTA (todos os botões):** "Quero orientação"
- **Fechamento:** "Seu nome é a sua digital no mercado."

## 4. Visual e hierarquia

Direção visual baseada na referência enviada: hero em card arredondado com céu azul, títulos centralizados e leves, rótulos em fonte mono e blocos em grade (bento). A paleta fica só no azul da marca, sem verde.

- **Cores:** azul da marca `#3800FF` no topo do céu, clareando até lilás `#B9C0FF`. Lilás claro `#ECE8FF` em blocos de apoio, grafite `#0E0E12` e cinza `#F2F2F4`. Os botões são brancos sobre o azul e azuis sobre o branco.
- **Tipografia:** Geist nos títulos e no texto, Geist Mono nos rótulos, menus e botões.
- **Hero:** título com segunda parte em tom mais claro, dois botões ("Como funciona" e o CTA de WhatsApp) e 9 cards do mesmo tamanho dispostos em arco 3D convexo, mostrando as etapas do serviço. São ilustrações, sem números. O hero e a faixa rolante cabem juntos na primeira tela (100vh), e os espaçamentos se ajustam à altura da janela.
- **Faixa rolante:** no lugar dos logos de clientes, que não foram enviados, mostra os públicos e as etapas do serviço.
- **Títulos de seção:** pílulas com ícones no meio da frase, como na referência; uma delas usa a digital do logo.
- **CTA:** aparece no topo, no hero, no bloco de risco, no fim da página e no botão flutuante. No mobile o botão do topo some e os cards do hero viram um carrossel lateral.
- Animações leves de entrada, desligadas para quem usa "reduzir movimento".
- **Diferença em relação à referência:** sem notas, número de clientes nem estatísticas. O briefing não traz esses dados, e eles não devem ser inventados.

## 5. Pontos técnicos e pendências

**Implementado**
- Link do WhatsApp definido em um único lugar (`WA_URL` no script) e aplicado a todos os botões.
- Cada clique envia o evento `clique_whatsapp` ao `dataLayer`, com a posição do botão (`header`, `hero`, `risco`, `como-funciona`, `card-<público>`, `final` ou `flutuante`). Use a variável `cta_posicao` no GTM para separar por botão.
- Favicon e ícone para iPhone gerados a partir do logo.

**Pendências (o cliente precisa enviar ou validar)**
1. **Domínio e hospedagem:** o briefing diz "Não". Falta definir onde a página será publicada.
2. **Tag Manager:** instalado (`GTM-MZPW343J`). Falta criar no GTM o acionador do evento personalizado `clique_whatsapp` e as tags de conversão (GA4 / Google Ads / Meta).
3. **Rodapé legal (obrigatório antes de publicar):** nome do advogado responsável ou da sociedade de advogados e número de inscrição na OAB (Código de Ética, art. 44), além de CNPJ e link de Política de Privacidade (LGPD). Há um comentário no HTML marcando o lugar.
4. **Prova social:** o briefing não traz depoimentos, número de marcas registradas nem tempo de atuação. Pelo Provimento 205/2021, depoimentos de clientes e números de casos usados para atrair clientela também devem ser evitados, então a página segue sem prova social.
5. **Foto ou equipe:** nenhuma foto da equipe foi enviada. O carrossel usa fotos ilustrativas de banco de imagens, sem apresentar ninguém como cliente.
6. **Validação jurídica final:** a revisão abaixo foi feita com base nas regras da OAB, mas quem assina a publicidade é o advogado responsável, que deve validar o texto final.
7. **Valores:** a página não fala em preço, gratuidade nem desconto (vedado pelo Provimento 205/2021, art. 3º, I).

## Conformidade com a OAB (Provimento 205/2021 e Código de Ética)

**Ajustes feitos na copy**
- Removido "especialista" e "Atendimento especializado". **Atualização (10/12, pedido do Jeferson):** toda palavra que remete a "jurídica" saiu da página, e voltou a expressão "orientação especializada em registro de marcas". Se a publicidade for de um escritório de advocacia, o advogado responsável deve validar o uso de "especializada", já que a OAB exige título ou notória especialização para anunciar especialidade.
- O selo "Diferencial" virou "Como atendemos", e a frase comparativa "não em tudo ao mesmo tempo" saiu: o provimento veda expressões de autoengrandecimento e comparação.
- A seção "O risco de deixar para depois" virou "Por que registrar", com tom informativo. Saíram apelos ao medo como "Tenho medo de perder o nome" e "Correr o risco de ter que parar".
- A frase sobre exclusividade agora segue o texto da lei: o direito de uso exclusivo é adquirido pelo registro no INPI (Lei 9.279/96, art. 129).
- "Fale com um especialista" saiu do CTA final.

**O que já estava em conformidade**
- Sem promessa de resultado (o texto fala em "desfecho administrativo", não em "aprovação garantida").
- Sem preço, gratuidade ou desconto.
- Sem depoimentos, números de clientes ou ostentação.

**Pontos para o advogado responsável decidir**
- **Quantidade de botões:** são 16 botões "Quero orientação" (um em cada card do carrossel). O texto do botão é informativo, mas a repetição pode ser lida como insistência na captação. A opção mais conservadora é tirar o botão dos cards e manter os principais.
- **Nome "Instamarcas":** confirmar como a marca se relaciona com o escritório inscrito na OAB, já que sociedades de advogados têm regras próprias sobre a razão social.
- **Anúncios pagos:** o impulsionamento é permitido para conteúdo informativo. Os anúncios que levam a esta página devem seguir o mesmo tom.

## Imagens do carrossel ("Para quem é")

Fotos do Unsplash, com licença de uso comercial sem obrigação de crédito. Estão em `assets/cards/`, cortadas em 960×792.

| Arquivo | Foto | Autor |
|---|---|---|
| mei.jpg | https://unsplash.com/photos/woman-working-on-a-laptop-in-a-cozy-living-room-OfuwkI80iPY | Vitaly Gariev |
| microempresa.jpg | https://unsplash.com/photos/a-smiling-woman-stands-in-her-coffee-shop-QGg-vsPYbu8 | Vitaly Gariev |
| autonomo.jpg | https://unsplash.com/photos/man-wearing-glasses-typing-on-a-laptop-at-a-desk-s_wFwaSWqsY | Vitaly Gariev |
| loja-online.jpg | https://unsplash.com/photos/woman-checking-package-with-phone-near-laptop-and-boxes-k63Or81F8-M | Rifki Kurniawan |
| novo-negocio.jpg | https://unsplash.com/photos/woman-holding-open-sign-in-restaurant-u3ewX3XvrYk | Vitaly Gariev |
| servicos.jpg | https://unsplash.com/photos/hairstylist-blow-drying-client-hair-FkAZqQJTbXM | Adam Winger |
| especialista.jpg | https://unsplash.com/photos/two-business-people-reviewing-documents-together-8k5j5z6ZYT4 | Vitaly Gariev |
| online.jpg | https://unsplash.com/photos/person-in-red-and-black-plaid-long-sleeve-shirt-using-black-laptop-computer-HJmxky8Fvmo | Dylan Ferreira |
| acompanhamento.jpg | https://unsplash.com/photos/a-woman-sitting-at-a-table-with-lots-of-papers-ZH4FUYiaczY | Dimitri Karastelev |
| conversa.jpg | https://unsplash.com/photos/woman-smiling-while-looking-at-her-smartphone-NtFfR3xULbQ | Vitaly Gariev |

São fotos ilustrativas de banco de imagens, não de clientes nem da equipe. Se o escritório tiver fotos próprias, basta substituir os arquivos mantendo os nomes.
