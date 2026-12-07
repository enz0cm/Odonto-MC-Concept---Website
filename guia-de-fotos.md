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

Cada unidade tem uma seção `.unit-carousel` no `index.html`. Adicione ou substitua um item `.gallery-slide` dentro da `.gallery-stage` da unidade correspondente. A ordem dos itens define a sequência e o contador.

```html
<div class="gallery-slide">
  <img src="assets/images/jardim-consorcio/consultorio-janelas.webp"
       alt="Consultório 2 do Jardim Consórcio" data-room="Consultório 2"
       width="1200" height="1600" loading="lazy" decoding="async">
</div>
```

Use as dimensões reais do arquivo. O texto alternativo identifica o ambiente para leitores de tela. Nos consultórios, `data-room` fornece o título curto da janela de ampliação. As imagens mantêm as proporções originais na página e na ampliação.

As abas alternam entre as unidades e guardam a última foto vista em cada uma. Setas, teclado e gesto horizontal funcionam no painel e na ampliação. Sem JavaScript, os links levam a cada unidade e as imagens aparecem em sequência.

## Hero

A fotografia fica no elemento `img` de `[data-media="hero"]`. A recepção da unidade Jardim Consórcio aparece à direita em telas largas e acima do texto em telas estreitas. As regras de `--hero-position` controlam cada enquadramento. Ajuste o gradiente ao trocar a foto. Mantenha `fetchpriority="high"`, as dimensões reais e a carga imediata.

Se houver vídeo da unidade, guarde-o em `assets/videos/` e cadastre o caminho em `MEDIA.hero.video`. A fotografia do HTML funciona como capa e alternativa estática. O código já prevê reprodução muda em loop e controle de pausar ou retomar. O vídeo só inicia com a foto carregada, quando o hero está visível e com movimento reduzido desativado.

## Logo e retratos

A logo utiliza o JPEG original em `assets/images/marca/`, com `object-fit: contain` e composição com o fundo claro. O tamanho é controlado no CSS para o cabeçalho e o rodapé.

Para adicionar retratos reais e autorizados, coloque os arquivos em `assets/images/equipe/` e use `MEDIA.claudiney` e `MEDIA.tatiana` para configurar a fonte e o enquadramento. Também é possível inserir o elemento `img` dentro do `.media-slot` correspondente para disponibilizá-lo sem JavaScript.

## Conferência de uma nova imagem

- Confirme a unidade e procure por dados pessoais visíveis antes de distribuir a foto.
- Use caminhos relativos e nomes descritivos. Preserve os originais fora do pacote do site e otimize os arquivos servidos.
- Confira as bordas da imagem inteira em celular e desktop, o contraste do hero e a ampliação de cada foto.
- Atualize o inventário com a origem e inclua a mídia no ZIP junto ao HTML.
