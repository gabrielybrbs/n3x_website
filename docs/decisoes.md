# Decisões da N3X

Respostas às perguntas da auditoria (26/09/2026). Este é o documento de referência para conteúdo, dados e escopo. Qualquer mudança de decisão deve ser registrada aqui antes de ser aplicada no site.

## Negócio e posicionamento

| Tema | Decisão |
| --- | --- |
| Perfil | Startup que presta serviços a empresas de qualquer área, órgãos públicos e pessoas físicas. |
| Objetivo do site | **Credibilidade** e conversão pelo **WhatsApp**. |
| Pilares | Desenvolvimento, Infraestrutura e Monitoramento, **com o mesmo peso**. |
| Percepção desejada | **Empresa estabelecida.** A frase "Time pequeno, resposta direta" sai. |
| Tratamento | **"Nós"**, no tom do manual: moderno e sério, sem jargão desnecessário. |
| Localização | Macapá-AP, com **atuação em todo o Brasil**. A cidade aparece, mas não é o foco. |
| CNPJ / razão social | Não exibir. |

## Dados de contato

| Canal | Valor | Situação |
| --- | --- | --- |
| Domínio | `https://n3x.com.br` | Ativo |
| WhatsApp | (96) 99187-8067 → `https://wa.me/5596991878067` | Ativo; é o canal principal. **O número não aparece no texto do site**, só nos links dos botões (decisão de 27/09/2026) |
| Instagram | `https://www.instagram.com/n3x_software/` | Ativo (URL sem parâmetros de rastreio) |
| Facebook, LinkedIn, TikTok | — | Estrutura pronta, comentada no HTML até existir o link (ver README) |
| E-mail | — | Não existe e-mail oficial; não aparece no site |

## Conteúdo

- **Textos dos pilares e do conceito N/3/X:** valem os do manual e do kit digital.
- **Seção "O que significa N3X":** permanece, mais abaixo na página. A N3X considera importante transmitir o significado do nome.
- **Equipe:** sem seção por enquanto.
- **Ajustes visuais (27/09/2026), a pedido da N3X:**
  - **Logo do cabeçalho.** A N3X testou a versão com slogan (200 px e depois 150 px) e voltou para a **secundária, sem slogan**, com 112 px, como o manual recomenda para cabeçalhos. Cabeçalho com 72 px de altura. O rodapé mantém a versão principal (com slogan), com 200 px.
  - **Focos de luz.** Manchas de luz radiais e estáticas nas seções após o hero, como no site anterior, em ciano, azul e um toque de lilás, afastadas das laterais e contidas na seção.
  - **Rótulos de seção com brilho neon** e losango em degradê, como no site anterior (só rótulos que abrem seções e o do hero; mais sutil no tema claro).
  - **Foco de luz que segue o cursor** nos cards de Serviços, como no site anterior (sem a inclinação 3D), só em dispositivos com mouse.
  - **Redes sociais só no rodapé:** o card "Redes sociais" saiu da seção Contato, que ficou só com o card do WhatsApp.
  - **Espaçamento reduzido entre seções:** 80 px no desktop e 56 px no celular (antes 112 px e 72 px).
  - **Sem linhas entre seções.** As bordas entre seções saíram; fundos alternados, rodapé e grafismo do hero passam de um para o outro em degradê.
  - **Símbolo X animado** do site anterior, com as cores da nova paleta. Primeiro na seção "O nome"; depois movido para o **hero**, à direita do título (em teste). No hero, as faixas diagonais saem para não disputar espaço com o X; ficam as listras de fundo e um foco de luz. É uma exceção à opção (b) de movimento: as animações contínuas (órbitas, sinais, pulsos) ficam restritas a essa ilustração e são desativadas com "reduzir movimento".
- **Faixa de chamada (27/09/2026):** "Diagnóstico gratuito da sua infraestrutura" foi trocado por "Quer entender como a N3X pode se encaixar na sua operação?", com botão "Solicitar orçamento" (WhatsApp com mensagem pronta sobre orçamento). Deixou de ser dado de demonstração.
- **Removidos em 27/09/2026:** a frase de pronúncia do nome ("nex" / "N-três-X") e o card "Atuação" da seção Contato. Macapá-AP e "todo o Brasil" continuam na seção Sobre; no rodapé fica só "Macapá-AP".
- **Projetos entregues (17/12/2026):** nova seção `#projetos`, depois de Serviços, com Festival Quebramar (realização Baluarte Cultural), Taça das Favelas Amapá (realização CUFA Amapá) e Klivon (produto da N3X). O texto de cada card segue o escopo das propostas comerciais e, no Klivon, o que a N3X informou (design, desenvolvimento, hospedagem, monitoramento, suporte e manutenção). Não entram valores, nem números dos eventos atribuídos à N3X. Os prints ficam em `public/assets/projetos/`; ao refazer, capture em 1440×900 e reduza para 960×600 em WebP.
- **Clientes:** os logos ainda não foram entregues. A seção fica **pronta e oculta** até os arquivos chegarem (ver [plano](plano-implementacao.md#clientes)).
- **Dados de demonstração:** a N3X autorizou gerar números e ofertas de exemplo, que **são fictícios** no momento. Eles ficam concentrados e marcados no código com `data-demo` para facilitar a troca. Ver a seção abaixo.

### Dados de demonstração (fictícios, autorizados pela N3X)

| Dado | Onde aparece |
| --- | --- |
| Disponibilidade com SLA de 99,9% | Serviços › Monitoramento; faixa de destaques no Início |
| Monitoramento 24/7 | Serviços › Monitoramento; faixa de destaques |
| Relatórios mensais | Item do card de Monitoramento (texto do kit) |
| Painel ilustrativo: disponibilidade 99,98%, serviços online 28/28, tempo de resposta 184 ms | Serviços › Monitoramento, identificado na tela como "Painel ilustrativo" |

**O que não será inventado:** nomes ou logos de clientes, depoimentos, quantidade de projetos ou clientes, anos de mercado e certificações. Esses dados apresentados como reais seriam enganosos.

> ⚠️ Antes de divulgar amplamente o site, confirme se a N3X consegue cumprir cada item acima como oferta real. Uma promessa publicada (por exemplo, o SLA) pode ser cobrada pelo cliente. Para localizar tudo: `rg -n 'data-demo' public/`.

## Estrutura e experiência

| Tema | Decisão |
| --- | --- |
| Formato | **Página única** com as seções Início, Serviços, Sobre e Contato (menu do kit, navegando por âncoras). Só a Política de Privacidade fica em página separada. *Revisto em 27/09/2026: a primeira versão tinha uma página por item do menu.* |
| Tecnologia | **HTML, CSS e JS puros**, sem framework ou build, com **caminhos relativos** para funcionar também ao abrir o arquivo direto ou pelo Live Server. |
| Contato | **Somente WhatsApp** por enquanto; não haverá formulário. |
| CTA no mobile | **Sempre visível**, em uma barra fixa no rodapé da tela. |
| Movimento | Opção **(b)**: entrada suave das seções e hover discreto. Sem animações contínuas, parallax ou inclinação 3D. |
| Tema | Site **pronto para tema claro e escuro**. Na primeira visita segue a preferência do sistema; um botão permite trocar e a escolha fica salva. |
| Documentos | Proposta, cartão e outros impressos **não entram** no site. |
| Referências externas | Nenhuma além do manual e do kit. |

## Privacidade (LGPD)

- **Controladora** indicada na política: **N3X**. O contato para assuntos de privacidade é o WhatsApp oficial.
- Sem formulário, analytics, pixels ou cookies de terceiros. Por isso não há banner de cookies.
- Fontes **hospedadas no próprio site**, sem Google Fonts, para não enviar o IP do visitante a terceiros.
- A preferência de tema é salva só no navegador (`localStorage`). Não é dado pessoal e não sai do dispositivo; isso fica descrito na política.
- A página `/privacidade` explica: dados tratados via WhatsApp, finalidade, base legal, retenção, direitos do titular (art. 18 da LGPD) e canal de contato.
- Se no futuro entrar analytics ou formulário, a política e o consentimento precisam ser revistos **antes** da publicação.

## Infraestrutura

| Tema | Decisão |
| --- | --- |
| Hospedagem | **Vercel** |
| Materiais de marca | Ficam **fora do que é publicado**, em `brand/`, como boa prática. |
| Assets antigos | Movidos para `brand/legado/`, não apagados. |
| Logo da assinatura de e-mail | Publicado em `/assets/brand/n3x-assinatura-logo.png`, pronto para quando existir um e-mail oficial. |
