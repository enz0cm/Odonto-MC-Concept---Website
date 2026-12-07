# Guia de fotos e mídias — Odonto Martins Castilho

## Arquivos incluídos

| Uso | Origem | Quantidade |
| --- | --- | --- |
| Galeria de Jardim Consórcio | `imagens consorcio.zip` | 7 |
| Galeria de Yervant Kissajikian | `imagens yervant.zip` | 4 |
| Fundo do hero | `imagem de fundo hero.zip` | 1, também usada na galeria de Jardim Consórcio |
| Logo do cabeçalho e rodapé | `images.zip` | 1 |

As fotografias estão em `assets/images/jardim-consorcio/` e `assets/images/yervant-kissajikian/`. O [inventário](assets/images/inventario.json) registra a origem, a ordem e o arquivo servido em cada caso. A galeria de Yervant inclui a versão da foto do consultório de parede cinza que já veio editada no ZIP. Os retratos dos profissionais e os vídeos podem ser adicionados quando forem fornecidos.

## Atualizar uma galeria

No `index.html`, cada unidade tem uma seção `.unit-carousel` identificada pelo título. Adicione ou substitua uma figura no `.gallery-stage` da unidade correspondente. O contador usa a quantidade de figuras desse painel, e a legenda vem do `figcaption`.

```html
<figure class="gallery-slide" style="--photo-position:50% 61%">
  <img src="assets/images/jardim-consorcio/recepcao.webp"
       alt="Balcão branco e painel de madeira com a marca Odonto Martins Castilho, na unidade Jardim Consórcio."
       width="1200" height="1600" loading="lazy" decoding="async">
  <figcaption>Recepção</figcaption>
</figure>
```

Use as dimensões reais do arquivo, texto alternativo descritivo e legenda curta. Ajuste `--photo-position` ao ponto de interesse da foto. A galeria usa um recorte na página e exibe a foto inteira no botão de ampliação. Sem JavaScript, as figuras aparecem em sequência com suas legendas e proporções originais.

As galerias têm setas e contadores independentes. Também aceitam as teclas de direção com foco nos controles e o gesto horizontal sobre a foto em dispositivos de toque. O conteúdo avança apenas por ação do visitante.

## Hero

A fotografia fica no elemento `img` de `[data-media="hero"]`. A recepção da unidade Jardim Consórcio aparece à direita em telas largas e acima do texto em telas estreitas. As regras de `--hero-position` controlam cada enquadramento. Ajuste a legenda e o gradiente ao trocar a foto. Mantenha `fetchpriority="high"`, as dimensões reais e a carga imediata.

Se houver vídeo da unidade, guarde-o em `assets/videos/` e cadastre o caminho em `MEDIA.hero.video`. A fotografia do HTML funciona como capa e alternativa estática. O código já prevê reprodução muda em loop e controle de pausar ou retomar. O vídeo só inicia com a foto carregada, quando o hero está visível e com movimento reduzido desativado.

## Logo e retratos

A logo utiliza o JPEG original em `assets/images/marca/`, com `object-fit: contain` e composição com o fundo claro. O tamanho é controlado no CSS para o cabeçalho e o rodapé.

Para adicionar retratos reais e autorizados, coloque os arquivos em `assets/images/equipe/` e use `MEDIA.claudiney` e `MEDIA.tatiana` para configurar a fonte e o enquadramento. Também é possível inserir o elemento `img` dentro do `.media-slot` correspondente para disponibilizá-lo sem JavaScript.

## Conferência de uma nova imagem

- Confirme a unidade e procure por dados pessoais visíveis antes de distribuir a foto.
- Use caminhos relativos e nomes descritivos. Preserve os originais fora do pacote do site e otimize os arquivos servidos.
- Revise o recorte em celular e desktop, o contraste do hero e a ampliação de cada foto.
- Atualize o inventário com a origem e inclua a mídia no ZIP junto ao HTML.
