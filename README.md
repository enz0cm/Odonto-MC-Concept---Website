# Odonto Martins Castilho

Site institucional estático em português, com as unidades Jardim Consórcio e Yervant Kissajikian, em São Paulo. O conteúdo, os estilos e o JavaScript estão no `index.html`; mídias e fontes ficam em `assets/`. Sem framework, etapa de compilação ou instalação de dependências.

## Abrir no VS Code e visualizar

1. Extraia o ZIP inteiro, mantendo a estrutura de pastas.
2. No VS Code, use **Arquivo → Abrir pasta** e selecione a pasta extraída.
3. Abra `index.html` diretamente no navegador. Para servir localmente, execute na pasta do projeto:

   ```sh
   python3 -m http.server 8000 --bind 0.0.0.0
   ```

4. Acesse `http://localhost:8000` no seu computador. Encerre o servidor com `Ctrl+C`.

Também é possível usar a extensão Live Server do VS Code. A extensão é opcional. Nenhuma dessas ações publica o site.

O conteúdo e as fontes locais podem ser usados sem internet. WhatsApp, Instagram e mapas precisam de conexão. Os mapas de cada endereço aparecem incorporados e usam carregamento nativo adiado (`loading="lazy"`). Os links de rota continuam disponíveis se os mapas não carregarem. Por serem serviços externos, os mapas podem iniciar conexões com o Google ao se aproximarem da área visível.

## Direção visual e experiência

Base azul-clara `#F2F8F9`, azul-marinho `#1A3548` e turquesa `#087382`, inspirados na logo. Títulos em Fraunces, leitura em Manrope, com alternativas do sistema. A composição usa espaço em branco, seções editoriais e áreas de mídia com proporções definidas. O turquesa aparece nos botões, indicadores e detalhes de interação. O hero ocupa toda a largura desde já: usa arte abstrata em CSS enquanto a fotografia não chega, e recebe a imagem real no mesmo espaço sem reconstrução. Uma sobreposição em gradiente preserva o contraste. A galeria usa composições abstratas temporárias, sem simular instalações.

Três escolhas tornam o site específico para esta clínica:

- Agendamento com escolha explícita da unidade e mensagens de WhatsApp próprias; os convites de tratamentos mantêm esse contexto.
- Implantes, Invisalign e estética com explicações e hierarquias próprias, conforme a prioridade recebida.
- Endereços, contatos, horários e mapas separados por unidade, sem atribuir as fotografias de Jardim Consórcio ao outro endereço.

## Arquivos e manutenção

- `index.html`: documento único, CSS e JavaScript inline, conteúdo institucional e dados estruturados.
- `assets/images/`: organização das mídias por unidade e finalidade.
- `assets/fonts/`: fontes locais e respectivas licenças, quando presentes no pacote.
- `guia-de-fotos.md`: inventário, arquivos pendentes, enquadramento, substituição de fotos e suporte futuro a vídeo.

Para editar textos, procure a seção correspondente no HTML. Dados das unidades também aparecem no rodapé, nos links de WhatsApp e no JSON-LD: mantenha todas as ocorrências coerentes. Não acrescente domínio final, URL canônica ou identificadores fictícios.

O atendimento informado é particular, sem convênios, de segunda a sexta-feira, das 8h às 19h. Dr. Claudiney Alves Martins — CRO/SP 104466 e Dra. Tatiana de Castilho — CRO/SP 71223 atendem nas duas unidades. A história confirmada é de **20 anos da clínica**; esse período não descreve a carreira individual dos profissionais.

## Pendências de mídia

Os quatro ambientes foram apresentados visualmente na conversa, mas os arquivos originais não ficaram disponíveis para copiar ao projeto. São todos da unidade Jardim Consórcio: recepção/balcão, apoio/café, consultório e sala de espera. A logo oficial foi recebida em `images.zip` e está incorporada no cabeçalho e rodapé, inclusive sem JavaScript. O JPEG original foi preservado byte a byte em `assets/images/marca/odonto-martins-castilho-logo.jpg`. Retratos dos profissionais, fotos da unidade Yervant Kissajikian e vídeos não foram fornecidos como arquivos.

As galerias usam artes abstratas temporárias e legendas de ambiente; o inventário registra as fotografias ainda ausentes. Não há fotos de banco de imagens, pessoas ou ambientes gerados, nem tentativa de redesenhar a logo. Os arquivos pendentes e os caminhos sugeridos constam no guia. **A versão com essas pendências essenciais não está pronta para publicação.**

## Revisão antes de publicar

A entrega desta etapa é local e não publica o site. Após incorporar as mídias reais, revise seus enquadramentos em 375px, 768px e 1440px, a leitura com zoom, os controles por teclado, os links de cada unidade e o conteúdo sem JavaScript. Confirme os dados com a clínica e o domínio final antes de habilitar indexação e URLs definitivas.

As entradas sutis de conteúdo respeitam a preferência por movimento reduzido. O conteúdo permanece disponível caso a animação ou o JavaScript falhe. O suporte a vídeo futuro prevê reprodução automática muda, em repetição, com imagem de capa e botão acessível de pausar/retomar; a preferência por movimento reduzido mantém a fotografia estática. Não há vídeo incluído nesta entrega.

Um pedido no WhatsApp solicita atendimento: não representa confirmação automática de consulta. Não há formulário, rastreadores ou coleta própria de dados nesta versão. Serviços externos seguem as regras de seus fornecedores.

## Movimento

O hero tem entrada sequencial do título, subtítulo e ações. A Clínica, galeria, tratamentos, equipe, unidades, FAQ e agendamento usam revelações por IntersectionObserver e Web Animations; menu, navegação ativa, botões e indicadores têm feedback próprio. Nenhum conteúdo depende de uma animação para ficar visível. `prefers-reduced-motion` desativa as entradas, o indicador de rolagem e o vídeo automático. Para ver os movimentos, abra `index.html` no navegador; PNGs de prévia são estáticos.
