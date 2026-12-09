# LP Registro de Marca — Instamarcas

Solicitante: Jeferson · Webdesigner: Paulo Jr
Página: `lp/index.html` (HTML estático, sem dependências além do Google Fonts)

## 1. Estratégia e promessa central

- **Message match com o anúncio:** o H1 repete a pergunta do anúncio ("Como registrar sua marca e proteger o nome do seu negócio?"). Quem clicou encontra exatamente a dúvida que tinha.
- **Promessa:** orientação jurídica especializada para registrar a marca no INPI, com análise inicial do caso e atendimento online para todo o Brasil.
- **Alavanca:** o risco de perder o nome (conflitos, notificações, impedimento de uso), seguido da solução em 4 etapas claras.
- **Conversão:** um único caminho, o WhatsApp, com o mesmo CTA em todos os botões.
- **Conceito visual:** a digital do logo vira metáfora: "seu nome é a sua digital no mercado".

## 2. Estrutura da página

| # | Seção | Função |
|---|---|---|
| 0 | Header fixo (logo + CTA) | CTA sempre visível no desktop |
| 1 | Hero | H1 do anúncio, para quem é, CTA, 3 entregas |
| 2 | Risco (fundo escuro) | O que acontece se não registrar |
| 3 | Como funciona | 4 etapas: orientação, viabilidade, protocolo no INPI, acompanhamento |
| 4 | Para quem é | MEI, microempresa, autônomo/pessoa física |
| 5 | Diferenciais | Os 4 diferenciais do briefing |
| 6 | FAQ | Objeções reais: necessidade, complexidade, medo de perder o nome, abrangência, próximo passo |
| 7 | CTA final | Fechamento com o conceito da digital |
| 8 | Rodapé | Logo e dados legais (pendentes) |
| — | Botão flutuante de WhatsApp | Em todas as rolagens |

## 3. Copy

Toda a copy está no `index.html`. Foi escrita só com as informações do briefing: sem números, prazos, preços, depoimentos ou garantias.

- **CTA (todos os botões):** "Quero orientação jurídica"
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
3. **Rodapé legal:** razão social, CNPJ, número de OAB do responsável e link de Política de Privacidade. Há um comentário no HTML marcando o lugar.
4. **Prova social:** o briefing não traz depoimentos, número de marcas registradas nem tempo de atuação. Se houver dados reais, há espaço entre as seções "Diferenciais" e "FAQ".
5. **Foto ou equipe:** nenhuma imagem de pessoas foi enviada. A página usa só a identidade visual.
6. **Revisão de conformidade:** como é publicidade de serviço jurídico, vale o escritório revisar a copy com base nas regras da OAB (Provimento 205/2021). A copy evita promessa de resultado de propósito.
7. **Valores:** o ticket não foi informado, e a página não fala em preço.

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
