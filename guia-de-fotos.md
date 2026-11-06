# Guia de fotos e mídias — Odonto MC Concept

Este documento acompanha a versão de desenvolvimento. Os espaços de mídia estão preparados para receber arquivos reais sem mudar a estrutura das seções. Fotografia profissional futura é uma evolução do material, não um requisito para continuar construindo o site.

## Inventário desta entrega

| Material | Identificação confirmada | Disponibilidade de arquivo |
| --- | --- | --- |
| Recepção com balcão e painel de madeira | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Ambiente de apoio/café | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Consultório com luz natural | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Sala de espera com parede azul | Jardim Consórcio | Visível na conversa; original não acessível para cópia |
| Logo oficial Odonto MC Concept | Marca | Visível na conversa; original não acessível para cópia |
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
      odonto-mc-concept-logo.svg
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

Esses são **nomes de destino sugeridos**, não uma lista de arquivos já entregues. Se a logo original vier em PNG ou outro formato adequado, mantenha a extensão real e ajuste sua referência. Não converta ou redesenhe a marca apenas para corresponder ao exemplo.

## Incorporar uma fotografia

1. Copie o arquivo real para o diretório da unidade ou finalidade correta.
2. Abra `index.html` e encontre `const MEDIA`. Cada entrada corresponde a um espaço marcado por `data-media`, como `hero`, `recepcao`, `consultorio`, `espera`, `apoio`, `claudiney` e `tatiana`.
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

Insira o elemento dentro de `.media-slot`, remova o bloco `.media-placeholder` e acrescente `has-media` à classe do espaço. Use as dimensões reais da imagem e preserve a legenda. O carregador ignora espaços que já contêm imagem ou vídeo, evitando duplicação. Na imagem principal do hero, use carregamento imediato e `fetchpriority="high"`; não use `loading="lazy"`. Remova a descrição de pendência quando o arquivo estiver incorporado e verificado. Para a logo, substitua o conteúdo de `[data-logo-slot]` pelo arquivo real com `object-fit: contain`, preservando toda a marca; não ative simultaneamente a substituição dinâmica em `MEDIA.logo`. Não há um espaço de foto Yervant no HTML atual; a unidade é apresentada pelos seus dados. Adicione uma figura nessa unidade somente quando existir material confirmado.

## Uso das fotos provisórias

- **Hero:** a recepção de Jardim Consórcio é candidata, com legenda identificando a unidade. Avalie a proporção antes de recortar, pois há marcas e elementos importantes no ambiente.
- **Ambientes:** recepção, sala de espera, consultório e apoio/café ficam agrupados como Jardim Consórcio. Apresente a identificação de forma legível.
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
2. Cadastre o caminho em `MEDIA.hero.video` e uma fotografia real de capa em `MEDIA.hero.poster`, conforme a configuração do `index.html`.
3. Preserve uma imagem em `MEDIA.hero.src` para a alternativa estática.
4. Use controles de vídeo reais, carregamento moderado e sem áudio automático. Não é necessário reproduzir automaticamente.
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
- Boa apresentação também sem JavaScript.
- ZIP atualizado com todos os arquivos utilizados e suas licenças, mantendo caminhos relativos.

O domínio final e as URLs públicas de imagem para compartilhamento social ainda precisam ser confirmados. A incorporação da logo e das fotografias essenciais faz parte da revisão anterior à publicação; esta etapa não publica o site.
