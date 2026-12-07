# Guia de fotos e mídias — Odonto Martins Castilho

Este documento acompanha a versão de desenvolvimento. Os espaços de mídia estão preparados para receber arquivos reais sem mudar a estrutura das seções. Fotografia profissional futura é uma evolução do material, não um requisito para continuar construindo o site.

## Inventário desta entrega

| Material | Identificação confirmada | Disponibilidade de arquivo |
| --- | --- | --- |
| Recepção com balcão e painel de madeira | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Ambiente de apoio/café | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Consultório com luz natural | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Sala de espera com parede azul | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Logo oficial Odonto Martins Castilho | Marca | Incluída: JPEG original 447×447 de `images.zip` |
| Retrato do Dr. Claudiney Alves Martins | Equipe | Não fornecido |
| Retrato da Dra. Tatiana de Castilho | Equipe | Não fornecido |
| Ambientes da unidade Yervant Kissajikian | Yervant Kissajikian | Não fornecidos |
| Vídeo real para o hero | Unidade a confirmar para cada gravação | Não fornecido |

As quatro fotos ambientais são provisórias, conforme informado. Não existem arquivos JPG, WebP ou variantes dessas fotos incluídos por suposição. Os espaços vazios são identificados, sem referências quebradas. Os diretórios reservados não significam que os arquivos sugeridos abaixo já existam.

## Organização dos arquivos

Use nomes descritivos em minúsculas, sem espaços ou acentos. Preserve os originais em uma cópia de segurança fora da distribuição do site. Para os arquivos utilizados no site, adote:

```text
assets/
  images/
    marca/
      odonto-martins-castilho-logo.jpg
    jardim-consorcio/
      recepcao-balcao.jpg
      ambiente-apoio-cafe.jpg
      consultorio-luz-natural.jpg
      sala-de-espera-parede-azul.jpg
    yervant-kissajikian/
      [adicionar somente fotos confirmadas desta unidade]
    equipe/
      dr-claudiney-alves-martins.jpg
      dra-tatiana-de-castilho.jpg
  videos/
    jardim-consorcio/
      [adicionar somente gravações reais e identificadas]
  fonts/
    [fontes e licenças incluídas na implementação]
```

A logo JPEG está incluída; os nomes das fotografias são **destinos sugeridos**, não arquivos já entregues. Se a logo original vier em PNG ou outro formato adequado, mantenha a extensão real e ajuste sua referência. Não converta ou redesenhe a marca apenas para corresponder ao exemplo.

## Incorporar uma fotografia

1. Copie o arquivo real para o diretório da unidade ou finalidade correta.
2. Abra `index.html` e encontre `const MEDIA`. Cada entrada corresponde a um espaço marcado por `data-media`, como `hero`, `jardim-recepcao`, `jardim-espera`, `jardim-consultorio`, `jardim-apoio`, `yervant-recepcao`, `yervant-espera`, `yervant-consultorio`, `yervant-apoio`, `claudiney` e `tatiana`. Como os nomes da galeria têm hífen, acesse-os por colchetes: `MEDIA['jardim-recepcao']`.
3. Informe no campo `src` um caminho **relativo** que exista, como `assets/images/jardim-consorcio/recepcao-balcao.jpg`.
4. Descreva o conteúdo no `alt`, sem inventar instalações, equipamentos ou pessoas. Confirme a legenda e a unidade.
5. Ajuste `position` para enquadrar o ponto importante da imagem, por exemplo `50% 50%` ou `50% 35%`. Esse valor corresponde a `object-position`.
6. Confira no navegador as versões de celular, tablet e desktop. Verifique se o arquivo carregou e se não houve corte de rosto, texto importante ou marca.

Mantenha a proporção definida pelo espaço e use `object-fit: cover` apenas quando o recorte for aceitável. Para logos, use `object-fit: contain` e preserve o arquivo inteiro. Uma foto nunca deve ser esticada para preencher uma área. Quando precisar exibir toda uma fotografia, prefira `contain`, ajuste a proporção do espaço ou use sua apresentação integral na galeria.

### Fotografia disponível também sem JavaScript

O cadastro `MEDIA` facilita a manutenção da versão de desenvolvimento. Ao incorporar as fotografias definitivas, mantenha também o elemento de imagem no HTML para que o conteúdo visual esteja disponível sem JavaScript:

```html
<img
  src="assets/images/jardim-consorcio/consultorio-luz-natural.jpg"
  alt="Consultório da unidade Jardim Consórcio com entrada de luz natural."
  width="1280"
  height="960"
  loading="lazy"
  decoding="async"
  style="object-position: 50% 50%"
>
```

Insira o elemento dentro de `.media-slot`, remova o bloco `.media-placeholder` e acrescente `has-media` à classe do espaço. Use as dimensões reais da imagem e preserve a legenda. O carregador reutiliza imagens já presentes no espaço, evitando duplicação. Na imagem principal do hero, use carregamento imediato e `fetchpriority="high"`; não use `loading="lazy"`. Remova a descrição de pendência quando o arquivo estiver incorporado e verificado.

Para o hero estático sem JavaScript, adicione manualmente `has-background` à seção `.hero` após incorporar a imagem real e deixe `MEDIA.hero.src` vazio para não duplicar a gestão da mídia.

Para a logo, inclua `<img class="brand-image" ...>` com caminho real e texto alternativo dentro dos dois elementos `[data-logo-slot]`, no cabeçalho e no rodapé, preservando toda a marca com `object-fit: contain`. Mantenha `MEDIA.logo.src` vazio nessa opção estática. Na opção dinâmica, cadastre `MEDIA.logo.src`: o mesmo arquivo é carregado nos dois espaços apenas quando a imagem carrega com sucesso. Não é necessária uma versão invertida da marca, pois ambos os fundos são claros.

Os espaços da galeria usam arte abstrata temporária; a ausência das fotografias de Yervant está registrada no inventário até a chegada de arquivos confirmados; não use uma imagem de Jardim Consórcio para preencher esses espaços.

## Duas galerias, navegação compartilhada

Cada painel usa `.unit-carousel` com `data-gallery-unit` identificando a unidade. Cada ambiente é uma `.gallery-slide` com `data-slide` de `0` a `3`. Os controles manuais e os indicadores `data-gallery-step` mantêm o mesmo índice nos dois painéis; não há avanço automático.

| Índice | Jardim Consórcio | Yervant Kissajikian |
| --- | --- | --- |
| 0 | `jardim-recepcao` | `yervant-recepcao` |
| 1 | `jardim-espera` | `yervant-espera` |
| 2 | `jardim-consultorio` | `yervant-consultorio` |
| 3 | `jardim-apoio` | `yervant-apoio` |

A existência de um espaço preparado não comprova um ambiente físico da unidade. Após receber arquivos reais, confira e ajuste o `alt` e a legenda para descrever apenas o que a fotografia mostra. Não é necessário substituir os controles para trocar a mídia; preserve a sequência e a identificação do painel. Sem JavaScript, as informações dos ambientes permanecem acessíveis, sem depender dos botões de navegação.

## Uso das fotos provisórias

- **Hero:** a recepção de Jardim Consórcio é candidata, com legenda identificando a unidade. Com o arquivo real, a mídia ocupa o fundo de toda a área visual do hero. Avalie a proporção antes de recortar, pois há marcas e elementos importantes no ambiente. Ajuste `position` para preservar o ponto principal em cada tela e mantenha contraste suficiente para o texto. Sem arquivo, o hero mantém fundo abstrato em CSS em toda a largura, com o mesmo enquadramento de texto e sobreposição. Não há simulação de fotografia.
- **Ambientes:** os painéis de Jardim Consórcio e Yervant Kissajikian têm identificação própria e navegação manual sincronizada. A ordem das posições é recepção, sala de espera, consultório e outro ambiente; em Jardim Consórcio, o último é apoio/café. Em Yervant, a quarta posição continua como ambiente a confirmar e não representa a existência de um espaço de café. As fotos disponíveis apenas como referência pertencem a Jardim Consórcio; os espaços de Yervant continuam identificados como pendentes até receber arquivos reais dessa unidade. A navegação não autoriza repetir as fotos de um endereço no outro.
- **Tratamentos:** um ambiente real pode acompanhar editorialmente os textos; sua presença não comprova equipamento, técnica específica ou resultado clínico.
- **Yervant Kissajikian:** aguarde uma foto confirmada dessa unidade. Não reutilize uma foto de Jardim Consórcio para representar o endereço.
- **Equipe:** use retratos reais e autorizados de cada pessoa. Não associe um nome a uma foto sem confirmação.

Não altere marcas presentes nas imagens, não reconstrua ambientes nem acrescente instalações. Não remova elementos reais para sugerir outra estrutura. A identidade atual usada nas fotografias deve permanecer fiel ao arquivo original.

## Evolução para fotografias profissionais

Uma seleção útil para cada unidade inclui recepção, sala de espera, consultório, entrada/fachada e detalhes reais do ambiente. A fachada só deve ser incluída quando fotografada e identificada; ela não está disponível nesta entrega.

Prefira luz natural e cores próximas às reais, mantendo coerência com madeira, superfícies claras e detalhes azuis. O layout já usa a paleta da marca e não precisa imitar literalmente a decoração.

Para retratos, mantenha espaço ao redor do rosto e evite recortes muito fechados. Para ambientes, registre opções horizontais e verticais. Evite pacientes identificáveis sem autorização, telas com prontuários, documentos e dados pessoais visíveis.

## Suporte futuro a vídeo no hero

O hero deve permanecer completo como fotografia. Não há controles de reprodução fictícios enquanto um vídeo real não estiver disponível.

Quando houver o arquivo:

1. Guarde-o em `assets/videos/` com nome descritivo e unidade confirmada.
2. Cadastre o caminho em `MEDIA.hero.video` e uma fotografia real de capa em `MEDIA.hero.poster`, conforme a configuração do `index.html`. O vídeo só inicia após a imagem carregar e quando o hero estiver visível; a imagem continua sendo a alternativa em caso de erro.
3. Preserve uma imagem em `MEDIA.hero.src` para a alternativa estática.
4. O suporte prevê reprodução automática muda, em repetição e na própria página (`muted`, `autoplay`, `loop`, `playsinline`), sem controles nativos visíveis. Preserve o botão próprio acessível de pausar/retomar: ele permite interromper o movimento e só aparece quando há vídeo real carregado. Não o substitua por um botão decorativo. Se a reprodução automática for bloqueada pelo navegador, mantenha a imagem de capa e permita iniciar pelo controle disponível.
5. Com `prefers-reduced-motion: reduce`, preserve a imagem estática. Não faça o download do vídeo apenas para ocultá-lo depois.
6. Caso o vídeo futuro tenha fala ou informação essencial, inclua legendas e alternativa textual correspondentes.

A fotografia de capa e o vídeo precisam corresponder à unidade informada na legenda. O suporte técnico não representa disponibilidade de uma gravação.

## Tamanho, desempenho e revisão

Exporte cópias otimizadas mantendo boa qualidade. Considere aproximadamente 1600–2000px na maior dimensão para imagens amplas e 800–1200px para retratos, ajustando ao material real e ao uso. Evite distribuir os originais muito pesados sem necessidade.

Só adicione `srcset` quando os arquivos de cada tamanho realmente existirem. Se gerar WebP ou AVIF, mantenha um formato compatível quando necessário e verifique os arquivos produzidos. Nunca invente variantes no HTML.

Após a substituição, confira:

- Arquivos no caminho e na extensão exatos, inclusive maiúsculas e minúsculas.
- Proporções preservadas em 375px, 768px e 1440px.
- Fotos principais sem carregamento tardio; imagens abaixo da primeira dobra com carregamento sob demanda.
- Legendas e textos alternativos coerentes com o conteúdo real.
- Nenhuma foto de uma unidade atribuída à outra.
- Nenhuma marca, rosto ou informação essencial cortada indevidamente.
- Boa apresentação também sem JavaScript, com acesso às duas unidades e às informações essenciais da galeria.
- Navegação manual sincronizada dos painéis e estados dos indicadores acessíveis por teclado.
- Botão acessível de pausar/retomar quando houver vídeo e imagem estática com preferência por movimento reduzido.
- ZIP atualizado com todos os arquivos utilizados e suas licenças, mantendo caminhos relativos.

O domínio final e as URLs públicas de imagem para compartilhamento social ainda precisam ser confirmados. A incorporação das fotografias essenciais faz parte da revisão anterior à publicação; esta etapa não publica o site.

A logo já está integrada por HTML estático nos dois espaços `[data-logo-slot]`. O arquivo .jfif recebido é um JPEG; a cópia .jpg tem os mesmos bytes, sem recorte, redesenho ou mudança de cor. Não substitua os elementos por texto. As composições CSS nas galerias são abstratas e decorativas: não representam a arquitetura real de nenhuma unidade.
