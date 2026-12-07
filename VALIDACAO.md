# Validação do site

## Galeria em fundo claro

- As 11 fotos foram conferidas inteiras na página e na ampliação em 320, 390, 768 e 1440 px. Foram verificadas a proporção, as bordas da área de exibição e a separação dos controles.
- Abas, contadores, teclado, gesto horizontal no celular, ampliação e retorno de foco passaram na verificação. As 11 fotos continuam disponíveis com JavaScript desativado.
- A área de fotos fica livre de legendas e miniaturas. O visualizador usa os nomes Consultório 1 e Consultório 2 para identificar os consultórios.

## Apresentação da clínica e galeria com miniaturas

- Conferidas as 11 fotos em tamanho inteiro, incluindo retratos e paisagens, na galeria e no visualizador ampliado. As imagens em tamanho original permanecem idênticas aos arquivos WebP da entrega anterior.
- Chromium em 12 larguras de 320 a 1920 px. Conferidas a troca de abas, a seleção direta por miniatura, a navegação por setas, teclado e gesto horizontal, e a retomada da última foto de cada unidade.
- Conferidos ampliação com navegação própria, fechamento por Escape, retorno de foco, acesso por link direto à unidade e disponibilidade de todas as fotos sem JavaScript.
- O texto, as legendas e a navegação foram revisados no desktop e no celular. A escolha de unidade para agendamento continua funcionando.
- Referências de apresentação e interação. [Galeria com miniaturas do Swiper](https://swiperjs.com/demos#thumbs-gallery) · [PhotoSwipe](https://photoswipe.com/) · [Abas no WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)

## Fotos das unidades, hero e rodapé

- Sete fotos de Jardim Consórcio e quatro de Yervant Kissajikian conferidas contra os ZIPs, com identificação de origem no inventário. O hero usa o mesmo arquivo da primeira foto de Jardim Consórcio.
- Chromium em 11 larguras de 320 a 1920 px. As galerias avançam de forma independente por setas, teclado e gesto horizontal. Verificados contador, retorno à primeira foto, ampliação integral, fechamento por Escape e retorno de foco.
- As 11 fotos ficam disponíveis sem JavaScript. O hero carrega a foto com prioridade e as galerias usam carregamento sob demanda.
- O contraste mínimo medido nas áreas de texto sobre o hero foi de 4,59:1 nas larguras amostradas. Os cantos da logo continuam da mesma cor do fundo no cabeçalho e no rodapé. O JPEG da marca permanece idêntico.
- Dados estruturados, tratamentos, profissionais, endereços, telefones, horários e os destinos de WhatsApp e Instagram conferidos em relação à versão anterior. A verificação de links externos foi feita sem abrir os serviços.
- A navegação manual segue a referência de rotulagem e foco do padrão de carrossel. [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/)

## Integração da logo e revisão de A Clínica

- A cor nos cantos do JPEG coincide com a do fundo no cabeçalho e no rodapé em Chromium, inclusive sem JavaScript. O arquivo original permanece byte a byte.
- A seção e sua navegação foram verificadas em 320, 375, 768, 851 e 1440 px. Os dois carrosséis permanecem sincronizados por setas, indicadores e teclado. Os oito ambientes ficam disponíveis sem JavaScript.
- O acesso à seção pelo link do hero, as animações e o seletor de unidade para o WhatsApp foram exercitados. Os dados estruturados e os dados de contato foram comparados com a versão anterior.

## Identidade Odonto Martins Castilho

- Chromium em 320, 375, 768, 851 e 1440 px, sem rolagem horizontal. Menu, carrosséis, FAQ, escolha de unidade, retorno de foco e comportamento sem JavaScript verificados.
- O JPEG de 447 × 447 px corresponde byte a byte ao arquivo de `images.zip`. A imagem carrega no cabeçalho e no rodapé com e sem JavaScript.
- Nome conferido no título da página, nos metadados, nos dois registros JSON-LD e nas mensagens de WhatsApp estáticas e geradas pelo diálogo. Telefones, endereços, horários, profissionais e CROs conferidos em relação à versão anterior.
- Os sete pares medidos de texto e fundo ficaram entre 5,54:1 e 11,88:1. As animações de entrada foram exercitadas e as capturas foram feitas com movimento reduzido.
- Os destinos externos foram conferidos sem abrir os serviços ou enviar mensagens.

## Redesign visual anterior

Testes executados em Chromium headless com servidor HTTP local. Não há framework ou etapa de build: a aplicação continua em `index.html`, com estilos e JavaScript inline e fontes locais.

## Executado nesta rodada

- **110/110 verificações de regressão aprovadas**: dados institucionais, JSON-LD, links e mensagens de WhatsApp, menu, diálogo e foco, dois carrosséis sincronizados, indicadores, mapas lazy e ausência de erros JavaScript/recursos locais ausentes.
- Responsividade em **375, 768 e 1440px**, inclusive texto a **200%**, sem rolagem horizontal. Corrigida a quebra dos nomes das unidades na galeria com texto ampliado.
- **18/18 verificações adicionais de design e movimento aprovadas**: hero realmente em largura total nas três telas, fundo cobrindo toda a área, três entradas sequenciais do título, animações em tratamentos/equipe/unidades/FAQ/agendamento, logo original nos dois pontos, ausência de mensagens técnicas nos placeholders do hero e da galeria, conteúdo sem JavaScript e preferência reduzida sem animações ativas.
- Após o ajuste de fechamento do menu, teste focado aprovado para abertura/fechamento por botão, Escape, retorno de foco e preferência por movimento reduzido, sem exceções.
- Revisão visual de capturas desktop e mobile do hero e da seção A Clínica. As artes abstratas são decoração temporária, não fotografias ou representações das instalações reais.
- Logo JPEG 1024×1024 extraída do ZIP e comparada byte a byte com o original. A alteração de extensão `.jfif` para `.jpg` não modificou o conteúdo, as proporções ou as cores. Aplicação estática com `object-fit: contain` no cabeçalho e rodapé; funciona sem JavaScript.
- Sintaxe JavaScript e `git diff --check` verificados.

Os movimentos usam Web Animations e IntersectionObserver sem bibliotecas adicionais. O CSS não esconde conteúdo aguardando uma animação: se JavaScript, Observer ou Web Animations falharem, a leitura permanece disponível. O indicador de rolagem possui animação finita; movimento reduzido desativa essa animação, as entradas e o vídeo automático.

## Limites e pendências

As três capturas mencionadas no briefing não foram anexadas nesta rodada. A revisão partiu da versão existente e das capturas geradas no navegador durante os testes.

Ainda faltam os arquivos copiáveis das fotografias dos ambientes (inclusive as quatro referências anteriores de Jardim Consórcio), retratos dos profissionais e imagens identificadas de Yervant Kissajikian. Nenhuma fotografia de ambiente ou pessoa foi inventada. O hero e as galerias usam composições abstratas em CSS até que as mídias reais sejam incorporadas. O inventário mantém essas pendências fora do conteúdo público.

Nenhum vídeo institucional foi fornecido. O suporte anterior a vídeo mudo, loop, pausa acessível e fallback permanece; a qualidade de um vídeo real não foi validada nesta rodada.

Nos testes, requisições a serviços externos foram interceptadas: URLs dos mapas e links de rota foram conferidos, mas o Google Maps não foi validado de ponta a ponta. WhatsApp e Instagram tiveram destinos verificados, sem envio de mensagens. A revisão automatizada de contraste não substitui uma auditoria completa com leitor de tela. Não há medição de Core Web Vitals em produção.

O site não foi publicado e ainda precisa da revisão das mídias reais antes da publicação.
